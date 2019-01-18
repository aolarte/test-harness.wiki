### Sidecar injection

Check config:

    kubectl get mutatingwebhookconfiguration istio-sidecar-injector -o yaml

Normally is with inclusion or exclusion:

    kubectl label namespace xxxx istio-injection=enabled --overwrite