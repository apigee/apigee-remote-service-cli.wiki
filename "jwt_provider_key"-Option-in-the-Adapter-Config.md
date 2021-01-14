Since Envoy Adapter v1.3.0, the `jwt_provider_key` is available to be used to configure which claim the adapter will use for authorization. This is useful as Envoy can support multiple JWT claims and this can limit the adapter to a specific JWT provider. (If not provided, the Envoy Adapter will loop over all the provided claims.)

With native Envoy, the value of `jwt_provider_key` is defined as the value of field `payload_in_metadata` in the `jwt_authn` filter (see https://github.com/apigee/apigee-remote-service-cli/blob/60dc389aa49864cd8c71573e6b93218684b1ab3e/templates/envoy-1.16/envoy-config.yaml#L50). This can be assigned to any arbitrary value.

With Istio, the `RequestAuthentication` CR is used to configure the `jwt_authn` filter for the sidecars which assigns the value of the `issuer` in the `JWTRule` as the `payload_in_metadata` name. Therefore, when using our default OAuth provider, it must be the URL of the `/token` endpoint in the `remote-service` API proxy.

To make the behavior consistent across Istio and native Envoy, our `samples create` command always use the `/token` endpoint URL in the Envoy configuration.