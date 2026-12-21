# 6.5 Docker, CI/CD & Azure Deployment

> **Module:** [06 – Practical & Production](README.md) · **Prev:** [Testing](04-testing.md) · **Next:** [System Design Round](06-system-design-round.md)

## Dockerfile (multi-stage)

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY ["Orders.Api/Orders.Api.csproj", "Orders.Api/"]
RUN dotnet restore "Orders.Api/Orders.Api.csproj"        # cached layer if csproj unchanged
COPY . .
RUN dotnet publish "Orders.Api/Orders.Api.csproj" -c Release -o /app/publish --no-restore

# Runtime stage – small image, no SDK
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
USER $APP_UID                                            # non-root user built into .NET 8+ images
EXPOSE 8080                                              # .NET 8+ default port is 8080
ENTRYPOINT ["dotnet", "Orders.Api.dll"]
```

Key points:
- **Multi-stage**: SDK only for build → much smaller final image.
- **Layer caching**: copy `.csproj` and restore first.
- **Non-root** user; .NET 8+ containers listen on **8080** by default (not 80).
- `dotnet publish /t:PublishContainer` can build images **without a Dockerfile**. (+)
- Smaller/safer images: `-alpine`, `-noble-chiseled` (distroless) variants.
- `.dockerignore` for `bin/`, `obj/`, `.git`.

## CI/CD pipeline

![CI/CD pipeline](images/cicd-pipeline.png)

<sub>Diagram source: [images/cicd-pipeline.mmd](images/cicd-pipeline.mmd)</sub>

```yaml
# GitHub Actions (simplified)
name: ci
on: { push: { branches: [main] }, pull_request: {} }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '10.0.x' }
      - run: dotnet restore
      - run: dotnet build -c Release --no-restore
      - run: dotnet test -c Release --no-build --collect:"XPlat Code Coverage"
      - run: docker build -t myregistry.azurecr.io/orders-api:${{ github.sha }} .
      # push to ACR, then deploy to staging → smoke tests → approval → production
```

- **CI**: build, test, static analysis, security scans (dependencies, containers), produce an artifact/image **once**.
- **CD**: deploy the **same artifact** to dev → staging → prod with environment config; approvals for prod.
- DB migrations as a pipeline step (EF bundle / idempotent script).

## Deployment strategies

| Strategy | How | Benefit |
|---|---|---|
| Rolling | Replace instances gradually | No extra infra |
| **Blue-green** | Two environments, switch traffic (App Service **deployment slots**) | Instant rollback |
| **Canary** | Small % of traffic to new version first | Limit blast radius |
| Feature flags | Deploy code dark, enable later | Decouple deploy from release |

## Azure hosting options

| Service | When |
|---|---|
| **App Service** | Simple web apps/APIs, slots, auto-scale, easy |
| **Azure Container Apps** | Containers/microservices without managing Kubernetes, scale to zero, Dapr, KEDA |
| **AKS** (Kubernetes) | Full control, many services, platform team |
| **Azure Functions** | Event-driven, small jobs, pay per execution |

Supporting services: **Key Vault** (secrets), **Managed Identity** (no passwords), **Application Insights / Azure Monitor** (observability), **Azure SQL**, **Azure Cache for Redis**, **Service Bus**, **API Management**, **Front Door** (global LB + WAF + CDN).

## Frequently asked interview questions

**Q1. Why use multi-stage Docker builds?**
<details><summary>Show answer</summary>

Build with the SDK image, run with the small runtime image: smaller size, fewer vulnerabilities, faster deploys.
</details>

**Q2. Describe your CI/CD pipeline.**
<details><summary>Show answer</summary>

PR: build + tests + analysis. Main: build once → image to registry → deploy to staging (migrations, smoke tests) → approval → production via slots/canary → monitor → rollback plan.
</details>

**Q3. How do you achieve zero-downtime deployment?**
<details><summary>Show answer</summary>

Rolling/blue-green/canary, readiness probes, graceful shutdown, backward-compatible DB migrations (expand–contract), and slot swaps with warm-up.
</details>

**Q4. App Service vs Container Apps vs AKS?**
<details><summary>Show answer</summary>

App Service: simplest PaaS for web apps. Container Apps: serverless containers for microservices without K8s ops. AKS: full Kubernetes control with highest operational cost.
</details>

**Q5. How do you manage secrets in Azure?** (+)
<details><summary>Show answer</summary>

Managed Identity + Key Vault (or Key Vault references in App Service settings), no secrets in code or pipelines; GitHub OIDC federation for deployments instead of stored credentials.
</details>

## ✏️ Common mistakes / corrections

- ❌ Building a different artifact per environment. ✔️ Build once, configure per environment.
- ❌ Container listening on port 80 in .NET 8+ by assumption. ✔️ Default is 8080; set `ASPNETCORE_HTTP_PORTS` if needed.
- ❌ Running containers as root. ✔️ Use `USER $APP_UID`.

## ❓ Scenario questions

**S1. A deployment broke checkout; rolling back takes 30 minutes. How do you improve?**
<details><summary>Show answer</summary>

Blue-green with deployment slots (instant swap back), canary releases, feature flags, automated smoke tests and alerting, backward-compatible migrations so rollback doesn't need DB rollback.
</details>
