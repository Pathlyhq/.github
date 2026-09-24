# Pathly

**Synthetic monitoring for teams that live in code.**

Pathly watches your HTTP endpoints and browser journeys from the outside.
When something breaks, you get a signed webhook, an incident, and an SLA trail — not a surprise from a customer.

- **Product**: [pathlyhq.com](https://pathlyhq.com/?utm_source=github&utm_medium=org_profile&utm_campaign=b2d)
- **Developers**: [pathlyhq.com/en/developers](https://pathlyhq.com/en/developers?utm_source=github&utm_medium=org_profile&utm_campaign=b2d)
- **OpenAPI**: `https://api.pathlyhq.com/public/openapi.json`
- **Auth**: `PATHLY_API_TOKEN` (Bearer, scopes, never commit the secret)

## Official integrations

| Tool | Package / repo | Install |
|------|----------------|---------|
| **Terraform / OpenTofu** | [`pathlyhq/pathly`](https://registry.terraform.io/providers/pathlyhq/pathly) · [terraform-provider-pathly](https://github.com/pathlyhq/terraform-provider-pathly) | `source = "pathlyhq/pathly"` |
| **TypeScript / JS** | [`@pathly/sdk`](https://www.npmjs.com/package/@pathly/sdk) · [pathly-sdk-typescript](https://github.com/pathlyhq/pathly-sdk-typescript) | `npm i @pathly/sdk` |
| **Python** | [`pathly`](https://pypi.org/project/pathly/) · [pathly-sdk-python](https://github.com/pathlyhq/pathly-sdk-python) | `pip install pathly` |
| **Go** | [pathly-sdk-go](https://github.com/pathlyhq/pathly-sdk-go) | `go get github.com/pathlyhq/pathly-sdk-go@v0.1.0` |
| **PHP** | [`pathlyhq/sdk`](https://packagist.org/packages/pathlyhq/sdk) · [pathly-sdk-php](https://github.com/pathlyhq/pathly-sdk-php) | `composer require pathlyhq/sdk` |
| **Ruby** | [pathly-sdk-ruby](https://github.com/pathlyhq/pathly-sdk-ruby) | `gem "pathly", git: "…"` |
| **Pulumi** | [`@pathly/pulumi`](https://www.npmjs.com/package/@pathly/pulumi) · [pathly-pulumi](https://github.com/pathlyhq/pathly-pulumi) | `npm i @pathly/pulumi` |
| **CDKTF** | [`@pathly/cdktf`](https://www.npmjs.com/package/@pathly/cdktf) · [pathly-cdktf](https://github.com/pathlyhq/pathly-cdktf) | `npm i @pathly/cdktf` |
| **Ansible** | [pathly-ansible](https://github.com/pathlyhq/pathly-ansible) | `ansible-galaxy collection install pathlyhq.pathly` |
| **GitHub Action** | [pathly-action](https://github.com/pathlyhq/pathly-action) | `uses: pathlyhq/pathly-action@v1` |
| **GitLab CI** | [gitlab.com/pathly1/provider/gitlab-ci](https://gitlab.com/pathly1/provider/gitlab-ci) | CI Catalog components |
| **Kubernetes** | [pathly-k8s-operator](https://github.com/pathlyhq/pathly-k8s-operator) | CRDs + operator (GHCR) |
| **Crossplane** | [pathly-crossplane](https://github.com/pathlyhq/pathly-crossplane) | Provider package (GHCR) |
| **Postman** | [pathly-postman](https://github.com/pathlyhq/pathly-postman) | Import collection |
| **IaC platforms** | [pathly-iac-platforms](https://github.com/pathlyhq/pathly-iac-platforms) | Spacelift / Env0 / Scalr |
| **OpenTofu examples** | [pathly-opentofu](https://github.com/pathlyhq/pathly-opentofu) | Drop-in modules |

## Quick start

```bash
export PATHLY_API_TOKEN=sp_…   # Settings → API keys on pathlyhq.com

# TypeScript
npm i @pathly/sdk

# Python
pip install pathly

# Terraform
# source = "pathlyhq/pathly"
```

Create a free **Solo** plan, issue a scoped key, never put the token in `.tf` files or git.

## Same API everywhere

All SDKs and providers call **`/v1`** with:

- `Authorization: Bearer $PATHLY_API_TOKEN`
- `Idempotency-Key` on writes
- `Retry-After` on `429`
- Cursor pagination (`limit` + `cursor`)

Browser journeys stay in the console (credentials must not land in state or playbooks).

## Links

- [Developers docs](https://pathlyhq.com/en/developers?utm_source=github&utm_medium=org_profile&utm_campaign=b2d) (FR / EN / ES / DE)
- [Status & product](https://pathlyhq.com/?utm_source=github&utm_medium=org_profile&utm_campaign=b2d)
- Author: **Pathly** · **Simon Raynaud** · keyral

---

© Pathly · Built for DevOps, SRE and platform teams.
