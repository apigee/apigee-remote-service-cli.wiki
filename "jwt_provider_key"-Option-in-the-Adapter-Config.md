Since v1.3.0, the `jwt_provider_key` can be used to configure which claim the adapter will use to construct the authorization context. This is useful as Envoy can possibly send a request with multiple JWT claims and only the one with its key matching the `jwt_provider_key` will be processed. If not provided, adapter will loop over all the given claims.

With native Envoy, the value of `jwt_provider_key` actually refers to the field `payload_in_metadata` in the `jwt_authn` filter (see https://github.com/apigee/apigee-remote-service-cli/blob/60dc389aa49864cd8c71573e6b93218684b1ab3e/templates/envoy-1.16/envoy-config.yaml#L50). And this can be assigned to any arbitrary value in theory.

However, with Istio, the `RequestAuthentication` CR needs to be used to configure the `jwt_authn` filter for the sidecars. As a matter of fact, Istio does provide users with the flexibility of configuring `payload_in_metadata`. Instead, this field will be assigned to the value of the `issuer` in the `JWTRule`. Therefore, in our case, it's the `/token` endpoint of the `remote-service` API proxy.

To make the behavior consistent across Istio and native Envoy, our `samples create` command will use the `/token` endpoint to configure the Envoy config.

When planning to use your own OAuth providers, please keep in mind the above information regarding what `jwt_provider_key` actually means and apply the proper configuration.