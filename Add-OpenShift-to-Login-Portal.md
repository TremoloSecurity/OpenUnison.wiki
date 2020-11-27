This page provides instructions for adding SSO to an OpenShift 4 cluster using an existing OpenUnison instance deployed to another cluster.

***Create a Secret***

On your OpenUnison cluster, create add a new key to your `orchestra-secrets-source` called `openshift_cluster_remote`.  

***Create `Trust` object***

Next, create a `Trust` object in the same cluster and namespace as OpenUnison.  Use the below example as a template.  Make sure to update the redirect for your cluster's URL:

```
apiVersion: openunison.tremolo.io/v1
kind: Trust
metadata:
  name: openshift
  namespace: openunison
spec:
  accessTokenSkewMillis: 120000
  accessTokenTimeToLive: 60000
  authChainName: LoginService
  clientId: openshift
  clientSecret:
    keyName: openshift_cluster_remote
    secretName: orchestra-secrets-source
  codeLastMileKeyName: lastmile-oidc
  codeTokenSkewMilis: 60000
  publicEndpoint: false
  redirectURI:
  - https://oauth-openshift.apps-crc.testing/oauth2callback/openunison
  signedUserInfo: false
  verifyRedirect: true
```

The most important part is the `redirectURI` setting.  The host should always be `oauth-openshift` with the domain of applications in your cluster.  This configuration is for Code Ready Clusters, so update your host accordingly.  The final component of the url, in this case `openunison`, needs to be the same as the name as the identity provider in your OpenShift's OAuth configuration.


***Configure OpenShift***

1. Login to OCP4
2. Go to `Administration` -> `Cluster Settings` -> `Global Configuration` -> `OAth`
3. Under `Identity Providers` click `Add` and choose `OpenID Connect`

Use this table to fill in the responses:

| Option   | Value |
| -------- | ----- |
| ClientID | `openshift` |
| Client Secret | The base64 decoded value of `openshift_cluster_remote` in your source secret  |
| Issuer URL | `https://orchestra.apps.mydomain.com/auth/idp/k8sIdp` *Make sure to replace apps.mydomain.com with your own domain* |

If your OpenUnison isn't using a commercially signed certificate, upload the PEM encoded certificate used by your OpenUnison's `Ingress`. 
 Leave the defaults for everything else and click "Add"

It will take a few minutes, but when you logout and try to login again you'll be presented with an option to login via `openunison`.
