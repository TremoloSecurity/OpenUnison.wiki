# FAQ and Troubleshooting

## Kubernetes

### I can't access the portal after its deployed

### How do I change OpenUnison's certificates?

OpenUnison's certificate when deployed in Kubernetes is hosted by the Ingress controller, not by the OpenUnison container its self.  When used for the login portal, we want to supply the CA certificate for two reasons:

1. So it can be embedded in the `kubectl` command correctly
2. So that the dashboard SSO works properly when validating the login process

Before moving forward you'll need:

1. A certificate with subject alternative names for your portal (`OU_HOST` / `network.openunison_host`) and your dashboard (`K8S_DASHBOARD_HOST` / `network.dashboard_host`).  If using impersonation, the impersonation host is needed too (`K8S_API_HOST` / `network.api_server_host`)
2. The certificate authority (CA) certificate that signed your certificate from #1
3. Any intermediate certs needed to complete the chain



### How do I monitor OpenUnison with Prometheus?

All of the Orchestra portals in https://github.com/OpenUnison have a `/metrics` endpoint that exposes all of the built in Java metrics from the prometheus simple client as well as the number of open sessions.  This endpoint is secured as OpenUnison is part of security and you don't want to leak information about your security systems.  By default, the service account for the Kube Prometheus project (https://github.com/coreos/kube-prometheus) is authorized but that can be changed.

First, update the `orchestra` `openunison` object in the `openunison` namespace (`kubectl edit openunison orchestrra -n openunison`), updating 

```
  - name: PROMETHEUS_SERVICE_ACCOUNT
    value: system:serviceaccount:monitoring:prometheus-k8s
```

to the service account you want to authorize.  Next, create an RBAC role and binding to allow the monitoring stack to query the `openunison-orchestra` `Service`:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  annotations:
    audit2rbac.liggitt.net/version: v0.7.0
  labels:
    audit2rbac.liggitt.net/generated: "true"
    audit2rbac.liggitt.net/user: system-serviceaccount-monitoring-prometheus-k8s
  name: monitoring-list-services
  namespace: openunison
rules:
- apiGroups:
  - ""
  resources:
  - endpoints
  - pods
  - services
  verbs:
  - get
  - list
  - watch
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  annotations:
    audit2rbac.liggitt.net/version: v0.7.0
  labels:
    audit2rbac.liggitt.net/generated: "true"
    audit2rbac.liggitt.net/user: system-serviceaccount-monitoring-prometheus-k8s
  name: monitoring-list-services
  namespace: openunison
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: monitoring-list-services
subjects:
- kind: ServiceAccount
  name: prometheus-k8s
  namespace: monitoring
```

Finally, create a service monitor in the `monitoring` namespace:

```
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  labels:
    release: prometheus-operator
  name: orchestra
spec:
  endpoints:
  - bearerTokenFile: /var/run/secrets/kubernetes.io/serviceaccount/token
    interval: 30s
    port: openunison-secure-orchestra
    scheme: https
    targetPort: 8443
    tlsConfig:
      insecureSkipVerify: true
  namespaceSelector:
    matchNames:
    - openunison
  selector:
    matchLabels:
      app: openunison-orchestra
```

Wait a few minutes, and you should see something similar to this in your openunison logs:
```

```
You'll also see the metrics available in your Prometheus dashboard.

