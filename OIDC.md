:warning: OpenID Connect login is in beta. Please report any problem on the [issue tracker](https://github.com/benjaminjonard/koillection/issues).

Koillection can let your users sign in with an OpenID Connect (OIDC) provider, such as Authentik, Authelia, Keycloak, Pocket ID or Zitadel.

## Provider setup

Create a new client (sometimes called "application") in your provider, with these settings :

| Setting                  | Value                                                         |
|--------------------------|---------------------------------------------------------------|
| Client type              | Confidential, with a client secret                            |
| Client authentication    | `client_secret_basic`                                         |
| Grant type               | Authorization code, with PKCE (`S256`)                        |
| Scopes                   | `openid`, `profile`, `email`                                  |
| Redirect URI             | `https://koillection.example.com/oidc/callback`               |
| Post logout redirect URI | `https://koillection.example.com/`                            |
| Back-channel logout URL  | `https://koillection.example.com/oidc/backchannel-logout` (optional) |

Replace `koillection.example.com` with your own domain.

## Koillection setup

Set the following environment variables, see the [Configuration page](https://github.com/koillection/koillection/wiki/Configuration) :

| Name                   | Description                                                   | Remarks                                                |
|------------------------|---------------------------------------------------------------|--------------------------------------------------------|
| OIDC_PROVIDER_URI      | The issuer URL of your provider                               | ex: `https://auth.example.com/application/o/koillection/`. OIDC is disabled when empty |
| OIDC_CLIENT_ID         | The client ID given by your provider                          | OIDC is disabled when empty                            |
| OIDC_CLIENT_SECRET     | The client secret given by your provider                      |                                                        |
| OIDC_PROVIDER_NAME     | Name displayed on the login button                            | Defaults to `OpenID Connect`                           |
| OIDC_AUTO_REGISTER     | Create an account for unknown users                           | `0` or `1`, defaults to `0`                            |
| PASSWORD_LOGIN_ENABLED | Allow users to sign in with their username and password       | `0` or `1`, defaults to `1`                            |

Restart Koillection. A "Sign in with ..." button appears on the login page.

A few things to know :
* `OIDC_PROVIDER_URI` must use HTTPS. Only a local address (`localhost`, `127.0.0.1`) is allowed in HTTP, for testing.
* Koillection reads `OIDC_PROVIDER_URI/.well-known/openid-configuration`, so the Koillection server must be able to reach your provider.
* The issuer announced by your provider must be the same as `OIDC_PROVIDER_URI`.
* If Koillection is behind a reverse proxy, check the `SYMFONY_TRUSTED_PROXIES` and `SYMFONY_TRUSTED_HEADERS` variables, otherwise the redirect URI sent to your provider will be wrong.

## Existing accounts

Existing users are not linked automatically, even if the email address is the same. Each user has to :
1. Sign in with their username and password
2. Go to their profile page
3. Click on "Link with ..." and sign in on the provider

They can then sign in with the provider. They can also unlink their account from the same page.

:warning: An account created by the provider has a random password. Before you unlink it, set a password in your profile, otherwise you won't be able to sign in again.

## Automatic registration

When `OIDC_AUTO_REGISTER` is `1`, Koillection creates an account the first time an unknown user signs in with the provider. The provider must send :
* an email address (`email`), verified (`email_verified`), and not already used by another account
* a username (`preferred_username`), between 2 and 32 characters, with only letters, numbers and underscores. If it looks like an email address, only the part before the `@` is used. It must not be already used by another account

:warning: Every user of your provider can then create an account on your Koillection instance. Only enable it if you control who has an account on your provider.

The very first account must still be created from the [First connection](https://github.com/koillection/koillection/wiki/First-connection) page.

## Disabling password login

When `PASSWORD_LOGIN_ENABLED` is `0`, the login form is hidden and users can only sign in with the provider.

:warning: Before you disable it :
* Link every existing account, starting with yours. An account that is not linked can no longer sign in.
* Password login is also disabled for the API, `/api/authentication_token` refuses all requests.

## Logout

When a user logs out of Koillection, they are also logged out of the provider (if it supports it), and sent back to the Koillection login page.

If you set the back-channel logout URL, a user who logs out of the provider is also logged out of Koillection.