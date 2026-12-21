# 4.1 JWT Authentication & Refresh Tokens

> **Module:** [04 – Security](README.md) · **Next:** [OAuth2 & OpenID Connect](02-oauth2-openid-connect.md)

## Authentication vs Authorization

- **Authentication (AuthN)**: *Who are you?* → produces a `ClaimsPrincipal` (`HttpContext.User`).
- **Authorization (AuthZ)**: *What are you allowed to do?* → policies, roles, claims.

## JWT in one minute

A JWT is `header.payload.signature` (Base64Url). The payload has **claims** (`sub`, `exp`, `iss`, `aud`, `role`…). The signature proves the token was issued by someone with the key and wasn't changed.

⚠️ A JWT is **signed, not encrypted**. Anyone can read the payload. Never put secrets or personal data in it.

- **HS256** (symmetric): same secret signs and verifies. Every verifying service needs the secret.
- **RS256/ES256** (asymmetric): private key signs (identity server), public key verifies (APIs fetch it from the JWKS endpoint). Preferred for multiple services.

## Setup in ASP.NET Core

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.Authority = "https://login.example.com";      // identity provider: discovers signing keys
        o.Audience  = "orders-api";
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromSeconds(30)         // default is 5 minutes!
        };
    });
builder.Services.AddAuthorization();

app.UseAuthentication();
app.UseAuthorization();
```

Issuing a token yourself (when the API is also the auth server – small systems):

```csharp
var creds = new SigningCredentials(new SymmetricSecurityKey(keyBytes), SecurityAlgorithms.HmacSha256);
var token = new JwtSecurityToken(
    issuer: "orders-api", audience: "orders-client",
    claims: [new(JwtRegisteredClaimNames.Sub, user.Id), new(ClaimTypes.Role, "Admin")],
    expires: DateTime.UtcNow.AddMinutes(15), signingCredentials: creds);
string jwt = new JwtSecurityTokenHandler().WriteToken(token);
```

(`JsonWebTokenHandler` in `Microsoft.IdentityModel.JsonWebTokens` is the newer, faster handler and is used by default in .NET 8+ JwtBearer.) (+)

## Access token + refresh token flow

![Refresh token flow](images/refresh-token-flow.png)

<sub>Diagram source: [images/refresh-token-flow.mmd](images/refresh-token-flow.mmd)</sub>

| | Access token | Refresh token |
|---|---|---|
| Lifetime | Short (5–15 min) | Long (days/weeks) |
| Sent to | Every API call (`Authorization: Bearer`) | Only the token endpoint |
| Format | JWT (usually) | Opaque random string stored **hashed** in DB |
| Revocable | Hard (stateless) | Yes (delete/mark in DB) |

**Refresh token rotation**: every refresh issues a **new** refresh token and invalidates the old one. If an old token is used again → it was stolen → revoke the whole token family.

## Logout / revocation with JWTs

JWTs are valid until `exp`. Options:
1. Short access token lifetime + revoke refresh token (most common).
2. Denylist of token IDs (`jti`) in Redis until expiry.
3. A "security stamp"/token version per user checked on each request (costs a lookup).

## Where to store tokens in a browser (+)

- `localStorage`: easy but readable by any XSS script.
- **HttpOnly, Secure, SameSite cookie**: not readable by JS; needs CSRF protection.
- Modern recommendation for SPAs: **BFF (Backend-for-Frontend)** pattern – the server keeps tokens, the browser only has a secure session cookie.

## Frequently asked interview questions

**Q1. Explain JWT structure. Is it encrypted?**
<details><summary>Show answer</summary>

Header (alg, typ), payload (claims), signature. Base64Url-encoded and signed, not encrypted (JWE is the encrypted variant). Anyone can decode it.
</details>

**Q2. How does an API validate a JWT without calling the identity server each time?**
<details><summary>Show answer</summary>

It checks the signature with the public key (fetched once from the JWKS/discovery endpoint and cached), plus `iss`, `aud`, `exp`, `nbf`.
</details>

**Q3. Why do we need refresh tokens?**
<details><summary>Show answer</summary>

To keep access tokens short-lived (smaller damage if stolen) without asking the user to log in again. Refresh tokens are revocable and rotated.
</details>

**Q4. How do you log out a user when using JWTs?**
<details><summary>Show answer</summary>

Revoke the refresh token, keep access tokens short, optionally denylist the `jti` until expiry or check a per-user token version.
</details>

**Q5. HS256 vs RS256?**
<details><summary>Show answer</summary>

HS256 uses one shared secret (anyone who can verify can also sign). RS256 uses a private/public key pair; APIs only need the public key. RS256 is better for many services and third parties.
</details>

## ✏️ Common mistakes / corrections

- ❌ Long-lived access tokens (days). ✔️ 5–15 minutes + refresh tokens.
- ❌ Storing refresh tokens in plain text. ✔️ Store a hash, like passwords.
- ❌ Not validating `aud`. ✔️ A token for another API could be accepted.
- ❌ Accepting `alg: none` or letting the token choose the algorithm. ✔️ Libraries block this by default; don't override validation.
- ❌ Forgetting default `ClockSkew` is 5 minutes. ✔️ A "1 minute" token actually works for ~6 minutes.

## ❓ Scenario questions

**S1. A user's account is disabled, but they can still call the API for 50 minutes. Why and how to fix?**
<details><summary>Show answer</summary>

The access token lifetime is 60 min and JWTs are stateless. Shorten lifetime, revoke refresh tokens on disable, and for sensitive cases check a user status/token version (cached) on each request.
</details>

**S2. You detect an old refresh token being reused. What should the server do?**
<details><summary>Show answer</summary>

Treat it as theft: revoke the entire refresh token family for that user/session, force re-login, log a security event.
</details>
