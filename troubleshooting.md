# FAQ and Troubleshooting

## Kubernetes

### I can't access the portal after its deployed

### How do I change OpenUnison's certificates?

### How do I monitor OpenUnison with Prometheus?

All of the Orchestra portals in https://github.com/OpenUnison have a `/metrics` endpoint that exposes all of the built in Java metrics from the prometheus simple client as well as the number of open sessions.  This endpoint is secured as OpenUnison is part of security and you don't want to leak information about your security systems.  By default, the service account for the Kube Prometheus project (https://github.com/coreos/kube-prometheus) is authorized but that can be changed.

First, update the `orchestra` `openunison` object in the `openunison` namespace (`kubectl edit openunison orchestrra -n openunison`), updating 

```
  - name: PROMETHEUS_SERVICE_ACCOUNT
    value: system:serviceaccount:monitoring:prometheus-operator-prometheus
```

to the service account you want to authorize.  Next, create an RBAC role and binding to allow the monitoring stack to query the `openunison-orchestra` `Service`:

```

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

