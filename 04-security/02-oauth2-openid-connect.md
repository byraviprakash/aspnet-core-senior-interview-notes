# 4.2 OAuth 2.0 & OpenID Connect

> **Module:** [04 – Security](README.md) · **Prev:** [JWT & Refresh Tokens](01-jwt-and-refresh-tokens.md) · **Next:** [Authorization Policies](03-authorization-policies.md)

## Simple idea

- **OAuth 2.0** = **authorization** framework. It lets an app get an **access token** to call an API **on behalf of** a user (or itself), without getting the user's password.
- **OpenID Connect (OIDC)** = **authentication** layer on top of OAuth 2.0. Adds an **ID token** (JWT about the user), `/userinfo` and standard scopes (`openid profile email`).

Interview one-liner: *OAuth 2.0 is about access (what can the app do), OIDC is about identity (who the user is).*

## Roles

| Role | Example |
|---|---|
| Resource owner | The user |
| Client | Your SPA / mobile / web app |
| Authorization server | Microsoft Entra ID, Auth0, Okta, Keycloak, Duende IdentityServer |
| Resource server | Your ASP.NET Core API |

## Grant types (flows)

| Flow | Use it for | Status |
|---|---|---|
| **Authorization Code + PKCE** | Web apps, SPAs, mobile apps (user login) | ✅ Recommended |
| **Client Credentials** | Service-to-service, no user | ✅ |
| **Device Code** | TVs, CLIs | ✅ |
| Refresh Token | Get new access tokens | ✅ |
| Implicit | Old SPAs | ❌ Deprecated (OAuth 2.1 removes it) |
| Resource Owner Password | App collects password | ❌ Avoid |

![Authorization code with PKCE](images/auth-code-pkce.png)

<sub>Diagram source: [images/auth-code-pkce.mmd](images/auth-code-pkce.mmd)</sub>

**PKCE**: client creates a random `code_verifier`, sends its hash (`code_challenge`) in the login request, and later proves possession by sending the verifier when exchanging the code. Stops a stolen authorization code from being used.

## ASP.NET Core

```csharp
// Web app (server-side) login with OIDC
builder.Services.AddAuthentication(o =>
{
    o.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    o.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(o =>
{
    o.Authority = "https://login.example.com";
    o.ClientId = "web-app";
    o.ClientSecret = builder.Configuration["Oidc:ClientSecret"];
    o.ResponseType = "code";          // auth code flow (PKCE is on by default)
    o.SaveTokens = true;
    o.Scope.Add("orders.read");
});

// API: just validates access tokens
builder.Services.AddAuthentication().AddJwtBearer(o => { o.Authority = "..."; o.Audience = "orders-api"; });
```

Service-to-service (client credentials) – get a token and cache it until near expiry (libraries like `Duende.AccessTokenManagement` or MSAL do this). (+)

## ID token vs access token

| | ID token | Access token |
|---|---|---|
| For | The **client** (who logged in) | The **API** (what is allowed) |
| Audience | Client ID | API |
| Send to API? | ❌ Never | ✅ |

## Frequently asked interview questions

**Q1. Difference between OAuth 2.0 and OpenID Connect?**
<details><summary>Show answer</summary>

OAuth 2.0 delegates authorization (access tokens for APIs). OIDC adds authentication: ID token, user info, standard claims.
</details>

**Q2. Which flow for an SPA? Why not Implicit?**
<details><summary>Show answer</summary>

Authorization Code + PKCE (or BFF). Implicit returns tokens in the URL fragment (leaks via history/referrer) and has no refresh-token safety; it is deprecated.
</details>

**Q3. Which flow for a background service calling another API?**
<details><summary>Show answer</summary>

Client Credentials. In Azure, prefer Managed Identity to avoid secrets.
</details>

**Q4. What is PKCE?**
<details><summary>Show answer</summary>

Proof Key for Code Exchange: a one-time secret (verifier/challenge) binding the authorization code to the client that requested it.
</details>

**Q5. What are scopes vs roles?** (+)
<details><summary>Show answer</summary>

Scopes limit what the **client app** may do on the user's behalf (delegated permissions). Roles describe what the **user** (or app) is allowed. An API often checks both.
</details>

## ✏️ Common mistakes / corrections

- ❌ "OAuth is an authentication protocol." ✔️ It's authorization; OIDC does authentication.
- ❌ Sending the ID token to APIs as a bearer token. ✔️ Use the access token.
- ❌ Putting a client secret in a SPA or mobile app. ✔️ Public clients can't keep secrets; use PKCE.

## ❓ Scenario questions

**S1. Your company has 5 apps and wants single sign-on. How would you design it?**
<details><summary>Show answer</summary>

Central identity provider (Entra ID/Keycloak/Duende), each app is an OIDC client using Auth Code + PKCE, APIs validate access tokens with audience/scopes, SSO via the IdP session cookie.
</details>

**S2. A partner company's server must call your API nightly. How do you secure it?**
<details><summary>Show answer</summary>

Register them as a client with client credentials (or certificate/private-key JWT auth), grant specific scopes, rate limit, audit, and rotate secrets.
</details>
