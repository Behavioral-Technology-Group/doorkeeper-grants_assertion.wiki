# Authenticating resource through 3rd party application

The general scenario for using this gem assumes you are running a web app on the server that tries to authenticate a resource against a 3rd party Oauth2 provider. Depending on the Oauth2 provider, there may be some limitations when using a standard authentication endpoint (eg. Google limits the possibility of authenticating from non-standard locations /aka. IPs/, which is probable as your app server is located elsewhere then the client). Therefore, appropriate workflow should be implemented - examples for the most popular providers can be found below.

## General approach

1. Client app (browser client, mobile app) obtains a short living `auth code` for the required scope.
2. The `auth_code` and provider name is send to our application:
```coffeescript
$.post 'https://domain.com/oauth2/token',
  client_id: d017e2ecd288d3141478af6667d9b7e1401e40b9c8e6290c52ad345dbd7b99fe
  client_secret: 67ac711924cc8c46cd4395c13cfe4af91eda7408dc27afbf030d3492445b02ffc
  grant_type: assertion
  provider: <provider_name>
  assertion: <auth_code>
```
3. Server calls 3rd party OAuth2 endpoint and exchanges `auth_code` for `access_token`, that can be used to obtain user data, allowed by the scope.

We will assume the provider-specific code is defined in a separate classes (eg. `ExternalAuth::Google`), which examples you will find below.

## Google

The strategy described in the introduction is fully supported by Google as [CrossClientAuth](https://developers.google.com/identity/protocols/CrossClientAuth).