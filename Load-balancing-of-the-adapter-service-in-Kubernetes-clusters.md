In the given sample configuration, a normal Kubernetes service is defined to expose the gRPC service from the Apigee Adapter. It is important to be aware that effective server-side load balancing is lacking here.

A normal Kubernetes service looks up the _iptables_ with a delicate rule such that it behaves as a load balancer for those selected pods. This is however not useful for services such as gRPC with long-lived TCP/TLS connections because the iptables will only be looked up throughout the life of one connection within which new requests will be sent to the same workload. This is precisely what we have here.

That said, this is often not a problem in our case. First of all, the number of Envoy proxies will be generally larger than that of the adapter in real use cases. As a result, each adapter instance will more or less receive a substantial number of requests. Secondly, the adapter is configured by default to terminate any TCP/TLS connection longer than 10 minutes. So there will be a redistribution of loads every _10 minutes_ regardlessly.

When proper load balancing is deemed necessary, it is in fact very easy to do so. Because Envoy, the adapter's gRPC clients, comes with the capability of configuring client-side load balancing. The change one will need to make is add the field `clusterIP: None` in the `spec` of the adapter service definition (note this `clusterIP` field is immutable so one may need to delete any existing service first). As such, the Kubernetes service becomes _headless_. With the given selector, it will simply returns a list of the pod IPs, which Envoy, whether managed by Istio or not, knows how to load balance!

More reading:
1. [Load balancing and scaling long-lived connections in Kubernetes](https://learnk8s.io/kubernetes-long-lived-connections)
2. [Headless Kubernetes services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services)