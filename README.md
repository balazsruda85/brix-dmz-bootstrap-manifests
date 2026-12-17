# BRIX DMZ bootstrap

A `charts/brix-dmz-bootstrap` Helm chart három alchartot telepít egy release-ben.
A `base` a klaszterszintű definíciókat (CRD-ket) és jogosultságokat adja, az `istiod` a vezérlőt.
Istio Gateway, Istio CNI és ztunnel nem része a telepítésnek.

A `traefik` az Istióval közös `istio-system` névtérben fut, és `LoadBalancer` típusú Service-t hoz létre.
Az IngressClass nem alapértelmezett. A lenti release-név mellett az Ingress erőforrásokon
a `spec.ingressClassName: brix-dmz-bootstrap-traefik` beállítással választhatod ki.

## Telepítés

A parancsokat a repó gyökeréből futtasd olyan klaszteren, ahol az Istio és a Traefik erőforrásait még nem kezeli másik release.

```sh
helm dependency build charts/brix-dmz-bootstrap
helm upgrade --install brix-dmz-bootstrap charts/brix-dmz-bootstrap \
  --namespace istio-system --create-namespace --wait
```

## Helyi ellenőrzés

A függőségek letöltése után futtasd az alábbi parancsokat.

```sh
helm lint charts/brix-dmz-bootstrap --strict
helm template brix-dmz-bootstrap charts/brix-dmz-bootstrap --namespace istio-system
```

Az alchartok beállításait a `values.yaml` megfelelő kulcsa alatt írhatod felül.
Verzióváltáskor módosítsd az érintett függőségek verzióját a `Chart.yaml` fájlban,
futtasd a `helm dependency update charts/brix-dmz-bootstrap` parancsot,
és a frissített `Chart.lock` fájlt is tedd verziókezelésbe.
