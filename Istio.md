## Sidecar injection

Check config:

    kubectl get mutatingwebhookconfiguration istio-sidecar-injector -o yaml

Normally is with inclusion or exclusion:

    kubectl label namespace xxxx istio-injection=enabled --overwrite

## Istio Ingress

### Get Istio Ingress external IP

    kubectl get service -n istio-system --field-selector "metadata.name=istio-ingressgateway" -o jsonpath='{.items[].status.loadBalancer.ingress[].ip}'
