# Networking

This trade-off aims at defining the most suited networking components for the Reference System platform's infrastructure.

The comparisons below address the Ingress Controller and Service Mesh choice.

## Ingress Controller

### Requirements

- Management of incoming web traffic, including certificates and TLS management, with high availability
- Protection/security of http/https endpoints
- Routing traffic to services, with Single Sign On
- Strong and native connection with IAM services, including management of authorizations
- Sending metrics to be monitored
- Open source solution

### Players

| | HTTP | HTTPS | High Availability | Native OpenID Connect integration | Metrics | Open Source
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Apache APISIX | &#9745; | &#9745; | &#9745; | &#9745;| &#9745; | &#9745; |
| Istio Ingress | &#9745; | &#9745; | &#9745; | &#9744;<sup>1</sup> | &#9745; | &#9745; |
| Kong | &#9745; | &#9745; | &#9745; | &#9744;<sup>2</sup> | &#9745; | &#9745; |
| NGINX Ingress | &#9745; | &#9745; | &#9745; | &#9744;<sup>1</sup> | &#9745; | &#9745; |
| Traefik proxy | &#9745; | &#9745; | &#9745; | &#9744;<sup>3</sup> | &#9745; | &#9745; |

<sup>1</sup> Not natively but can be extended with [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/).  
<sup>2</sup> Only supported with enterprise/commercial version.  
<sup>3</sup> Only supported with enterprise/commercial version but can integrate [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/) through [ForwardAuth](https://doc.traefik.io/traefik/v2.0/middlewares/forwardauth/).

### Conclusion

All the solutions are sufficient for Reference System.  
We prefer APISIX for the OpenID Connect plugin natively supported.

### References

- [Kubernetes Ingress Controllers, learnk8s.io.](https://docs.google.com/spreadsheets/d/191WWNpjJ2za6-nbG4ZoUMXMpUK8KlCIosvQB0f-oq3k/edit#gid=907731238)
- [Apache APISIX documentation.](https://apisix.apache.org/docs/ingress-controller/getting-started)
- [Istio Ingress documentation.](https://istio.io/latest/docs/)
- [Kong documentation.](https://docs.konghq.com/)
- [NGINX Ingress Controller documentation.](https://kubernetes.github.io/ingress-nginx/)
- [Traefik documentation.](https://doc.traefik.io/traefik/)

## Service Mesh

### Requirements

- Capacity to display communication exchanges between services
- Block/unblock traffic between services
- Sending metrics to be monitored
- Open source solution

### Players

| | Control traffic | Display exchanges | High Availability | Metrics | Ideal Ingress Controller | Sidecar | Resources overhead | Egress | Open Source | Support |
| --- | :---: | :---: | :---: | :---: | --- | --- | --- | :---: | :---: | --- |
| [Istio](https://istio.io/) | &#9745; | &#9745;<sup>1</sup> | &#9745; | &#9745; | Istio Ingress | Envoy |[Performance & scalability](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/) | &#9745; | &#9745; | Google, IBM |
| [Kuma](https://kuma.io/) | &#9745; | &#9745; | &#9745; | &#9745; | Kong Ingress | Envoy | | &#9744; | &#9745;<sup>2</sup> | CNCF sandbox, developed by Kong |
| [Linkerd](https://linkerd.io/) | &#9745; | &#9745; | &#9745; | &#9745; | Any |  Linkerd2 proxy | [Benchmarks](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/) | &#9745; | &#9745; | CNCF graduated, developed by Buoyant |
| [NGINX Service Mesh](https://www.nginx.com/products/nginx-service-mesh/) | &#9745; | &#9744; | &#9745; | &#9745; | NGINX Ingress Controller | NGINX+ | | &#9745; | &#9744;  | F5 |
| [Traefik Mesh](https://traefik.io/traefik-mesh/) | &#9745; | &#9744; | &#9744;<sup>3</sup> | &#9745; | Traefik proxy | None<br>Node pod proxy | | &#9744; | &#9745; | Traefik Labs |

<sup>1</sup> Rely on [Kiali dashboard](https://kiali.io/).  
<sup>2</sup> Enterprise grade with Kong Mesh.  
<sup>3</sup> Only supported with enterprise/commercial version.

### Conclusion 

NGINX Service Mesh require a enterprise grade subscription. Hence, it does not meet the conditions of Reference System.  

Istio and Linkerd are the two most mature solutions as they both already proved themselves in production workflows.
Istio became the most popular one thanks to the large feature set it provides plus its strong support. However, complexity is the cost for its flexibility. Moreover, the service mesh's need for this project are fairly basics.  

On the other hand, Linkerd strength lies in its performances and its ease of use. It also come along interesting features like a service communication map or egress management.

### References

- [The Service Mesh Landscape](https://layer5.io/service-mesh-landscape)
- [Service Mesh Comparison](https://servicemesh.es/)

## Conclusion

We consider the ingress controller APISIX combined with Linkerd for Service Mesh as the best fit regarding Reference System infrastructure.
