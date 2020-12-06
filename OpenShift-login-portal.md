Before deployment, pull the OpenUnison operator and image into a local registry.

| Image | Function |
| ----- | -------- |
| docker.io/tremolosecurity/betas:rheloperator | Certified operator |
| docker.io/tremolosecurity/betas:ocpsamllogin | OpenShift SAML2 Login Portal |

Throughout the rest of these instructions, replace these images with the local registry.

1. Create a project called `openunison`

`$ oc new-project openunison`

2.  Deploy the OpenUnison operator helm chart

```
helm repo add tremolo https://nexus.tremolo.io/repository/helm/
helm repo update
helm install openunison tremolo/openunison-operator --namespace openunison --set image=docker.io/tremolosecurity/betas:rheloperator
```

3. Create a source secret with random data for the unison keystore password and a shared secret to enable openunison and openshift to SSO

```
apiVersion: v1
type: Opaque
metadata:
  name: orchestra-secrets-source
  namespace: openunison
data:
  OU_OIDC_OPENSHIFT_SECRET: aW0gYSBzZWNyZXQ=
  unisonKeystorePassword: aW0gYSBzZWNyZXQ=
kind: Secret
```

4.  Create RBAC rules for the openunison service account:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: openunison-cr-update
  namespace: openunison
rules:
- apiGroups:
  - openunison.tremolo.io
  resources:
  - openunisons
  - users
  verbs:
  - '*'
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: openunison-cr-update
  namespace: openunison
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: openunison-cr-update
subjects:
- kind: ServiceAccount
  name: openunison-orchestra
  namespace: openunison
---
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: openunison
  name: openunison-secrets
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs:
  - get
  - list
  - watch
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: openunison-secrets
  namespace: openunison
subjects:
- kind: ServiceAccount
  name: openunison-orchestra
  namespace: openunison
roleRef:
  kind: Role
  name: openunison-secrets
  apiGroup: rbac.authorization.k8s.io
---
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: openunison
  name: openunison-trusts-get
rules:
- apiGroups: ["openunison.tremolo.io"]
  resources: ["trusts","portalurls","orgs"]
  verbs:
  - get
  - list
  - watch
---
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: openunison-trusts-get
  namespace: openunison
subjects:
- kind: ServiceAccount
  name: openunison-orchestra
  namespace: openunison
roleRef:
  kind: Role
  name: openunison-trusts-get
  apiGroup: rbac.authorization.k8s.io
---
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: openunison-openshift-identity
rules:
- apiGroups: ["user.openshift.io"]
  resources: ["users","groups","identities","useridentitymappings"]
  verbs: ["*"]
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: openunison-openshift-identity
subjects:
- kind: ServiceAccount
  name: openunison-orchestra
  namespace: openunison
roleRef:
  kind: ClusterRole
  name: openunison-openshift-identity
  apiGroup: rbac.authorization.k8s.io
```

5.  Create a new OpenUnison object.  Update this object for your host and metadata.  Note the `image` points to our pre-built image.

```
---
apiVersion: openunison.tremolo.io/v1
kind: OpenUnison
metadata:
  name: orchestra
spec:
  image: docker.io/tremolosecurity/betas:ocpsamllogin
  replicas: 1
  enable_activemq: false
  activemq_image: registry.connect.redhat.com/tremolosecurity/activemq:latest
  dest_secret: orchestra
  source_secret: orchestra-secrets-source
  hosts:
  - names:
    - name: openunison.apps.ocpdev.tremolo.dev
      env_var: OU_HOST
    ingress_name: openunison
  secret_data:
  - unisonKeystorePassword
  - OU_OIDC_OPENSHIFT_SECRET
  non_secret_data:
  - name: OPENSHIFT_CONSOLE_URL
    value: https://console-openshift-console.apps.ocpdev.tremolo.dev
  - name: OU_OIDC_OPENSHIFT_REIDRECT
    value: https://oauth-openshift.apps.ocpdev.tremolo.dev/oauth2callback/openunison
  - name: SESSION_INACTIVITY_TIMEOUT_SECONDS
    value: "900"
  - name: IGNORE_OPENSHIFT
    value: "true"
  openunison_network_configuration:
    open_port: 8080
    open_external_port: 80
    secure_port: 8443
    secure_external_port: 443
    secure_key_alias: "unison-tls"
    force_to_secure: true
    activemq_dir: "/tmp/amq"
    quartz_dir: "/tmp/quartz"
    client_auth: none
    allowed_client_names: []
    ciphers:
    - TLS_RSA_WITH_RC4_128_SHA
    - TLS_RSA_WITH_AES_128_CBC_SHA
    - TLS_RSA_WITH_AES_256_CBC_SHA
    - TLS_RSA_WITH_3DES_EDE_CBC_SHA
    - TLS_RSA_WITH_AES_128_CBC_SHA256
    - TLS_RSA_WITH_AES_256_CBC_SHA256
    path_to_deployment: "/usr/local/openunison/work"
    path_to_env_file: "/etc/openunison/ou.env"
  deployment_data:
    tokenrequest_api:
      enabled: false
    liveness_probe_command:
    - sh
    - -c
    - curl --insecure https://127.0.0.1:8443/check_alive | grep Anonymous
    readiness_probe_command:
    - sh
    - -c
    - curl --insecure https://127.0.0.1:8443/check_alive | grep Anonymous
  saml_remote_idp:
  - source:
      url: https://portal.apps.tremolo.io/idp-test/metadata/dfbe4040-cd32-470e-a9b6-809c8f857c40
    mapping:
      entity_id: IDP_ENTITY_ID
      post_url: IDP_POST
      redirect_url: IDP_REDIR
      logout_url: IDP_LOGOUT
      signing_cert_alias: idp-saml2-sig
      encryption_cert_alias: idp-saml2-enc
  key_store:
    static_keys:
    - name: session-unison
      version: 3
    - name: lastmile-oidc
      version: 1
    trusted_certificates: []
    key_pairs:
      create_keypair_template:
      - name: ou
        value: k8s
      - name: o
        value: Tremolo Security
      - name: l
        value: Alexandria
      - name: st
        value: Virginia
      - name: c
        value: US
      keys:
      - name: unison-tls
        tls_secret_name: unison-tls-secret
        import_into_ks: keypair
        create_data:
          sign_by_k8s_ca: false
          server_name: openunison.openunison.svc.cluster.local
          subject_alternative_names: []
          key_size: 2048
          ca_cert: true
      - name: unison-saml2-rp-sig
        tls_secret_name: unison-saml2-rp-sig
        import_into_ks: keypair
        create_data:
          sign_by_k8s_ca: false
          server_name: unison-saml2-rp-sig
          subject_alternative_names: []
          key_size: 2048
          ca_cert: false
```

6.  Complete SSO with your Saml2 IdP by adding `https://openunison.apps.ocpdev.tremolo.dev/auth/forms/saml2_rp_metadata.jsp` to your SAML2 Identity Provider trusts

7.  Configure an identity provider in OpenShift:

# SSO with OpenShift

1. Login to OCP4
2. Go to `Administration` -> `Cluster Settings` -> `Global Configuration` -> `OAth`
3. Under `Identity Providers` click `Add` and choose `OpenID Connect`

Use this table to fill in the responses:

| Option   | Value |
| -------- | ----- |
| ClientID | `openshift` |
| Client Secret | The base64 decoded value of `OU_OIDC_OPENSHIFT_SECRET` in your source secret  |
| Issuer URL | `https://orchestra.apps.mydomain.com/auth/idp/OpenShiftIdP` *Make sure to replace apps.mydomain.com with your own domain` |

Leave the defaults for everything else and click "Add"

It will take a few minutes, but when you logout and try to login again you'll be presented with an option to login via `openunison`.

# Running in Upstream Kubernetes

Running the OpenShift login portal in Kubernetes requires two changes to the OpenUnison object described above:

1.  If your Ingress doesn't have a default certificate for all URLs, add `secret_name` to `spec.hosts[0]` with the name of the `Secret` that holds your TLS secret.
2. If you want OpenUnison's operator to create a certificate, add the following to `spec.key_store.keys`:

```
        - create_data:
          ca_cert: true
          key_size: 2048
          server_name: ou.apps.192.168.2.111.nip.io
          sign_by_k8s_ca: false
          subject_alternative_names: []
        import_into_ks: certificate
        name: unison-ca
        tls_secret_name: ou-tls-certificate
``` 
3.  Add the following to `spec.non_secret_data` to tell openunison it is running in upstream kubernetes:

```
  - name: HOST_CLUSER
    value: k8s
```