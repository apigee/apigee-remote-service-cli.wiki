In the Istio service mesh, when mTLS is enabled (set to `STRICT` in the relevant namespaces), the Envoy adapter cannot be injected with an Istio sidecar. Otherwise sidecars managing the target workloads will not be able to communicate with the adapter.

Below is the brief explanation.

`EnvoyFilter` Istio CR is currently used to configure the `ext_authz` Envoy filter. Because the address of the Envoy adapter is not static, we cannot define a Envoy cluster with proper TLS configuration. Instead, `google_grpc` is used containing the target URI of the service (see: https://github.com/apigee/apigee-remote-service-cli/blob/60dc389aa49864cd8c71573e6b93218684b1ab3e/templates/istio-1.7/envoyfilter-sidecar.yaml#L36). As a result, mTLS cannot be effectively enforced for the `ext_authz` server.

The takeaway message is, do not inject an Istio sidecar into the Envoy adapter pod if you have `STRICT` mTLS globally, or switch to `PERMISSIVE` mTLS for the adapter workloads. 