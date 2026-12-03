# Pathly

**Pathly watches the path. Ping if it's up. Flow if a user can walk it. Chain if the services behind it hold.**

Uptime checks tell you the server answered. Pathly replays the journeys that matter (login, cart, checkout) in a real Chrome from the EU, and tells you which step broke, with a screenshot.

- **Try it without an account**: [pathlyhq.com/try-flow](https://pathlyhq.com/en/try-flow?utm_source=github&utm_medium=org_profile&utm_campaign=b2d)
- **Developers docs**: [pathlyhq.com/developers](https://pathlyhq.com/en/developers?utm_source=github&utm_medium=org_profile&utm_campaign=b2d) (EN / FR / ES / DE)
- **OpenAPI**: `https://api.pathlyhq.com/public/openapi.json`

## Start here

| | What | Use it for |
|---|---|---|
| **GitHub Action** | [pathly-action](https://github.com/Pathlyhq/pathly-action) · `uses: pathlyhq/pathly-action@v1` | Fail a deploy when a Ping, Flow or Chain is red |
| **CI gate demo** | [pathly-ci-gate-demo](https://github.com/Pathlyhq/pathly-ci-gate-demo) | A minimal workflow you can copy |
| **Terraform** | [terraform-provider-pathly](https://github.com/Pathlyhq/terraform-provider-pathly) · `source = "pathlyhq/pathly"` | Manage checks as code |

GitLab users: CI/CD Catalog components at [gitlab.com/pathly1/provider/gitlab-ci](https://gitlab.com/pathly1/provider/gitlab-ci).

## Auth

Create a key in **Settings → Tech → Integrations**, store it as `PATHLY_API_TOKEN` in your CI secrets. Never commit it, never put it in `.tf` files. All clients call `/v1` with `Authorization: Bearer`, `Idempotency-Key` on writes, `Retry-After` on `429`.

Browser journeys are recorded in the app, not in code: credentials must not land in Terraform state or playbooks.

<details>
<summary>Other clients (early, v0.1)</summary>

These thin clients wrap the same `/v1` API. They are early: pin a version and open an issue if something is missing.

- SDKs: [TypeScript](https://github.com/Pathlyhq/pathly-sdk-typescript) (`npm i @pathly/sdk`) · [Python](https://github.com/Pathlyhq/pathly-sdk-python) (`pip install pathly`) · [Go](https://github.com/Pathlyhq/pathly-sdk-go) · [PHP](https://github.com/Pathlyhq/pathly-sdk-php) (`composer require pathlyhq/sdk`) · [Ruby](https://github.com/Pathlyhq/pathly-sdk-ruby)
- IaC: [Pulumi](https://github.com/Pathlyhq/pathly-pulumi) · [CDKTF](https://github.com/Pathlyhq/pathly-cdktf) · [OpenTofu examples](https://github.com/Pathlyhq/pathly-opentofu) · [Ansible](https://github.com/Pathlyhq/pathly-ansible) · [Spacelift / Env0 / Scalr](https://github.com/Pathlyhq/pathly-iac-platforms)
- Kubernetes: [operator](https://github.com/Pathlyhq/pathly-k8s-operator) · [Crossplane provider](https://github.com/Pathlyhq/pathly-crossplane)
- [Postman collection](https://github.com/Pathlyhq/pathly-postman)

</details>

---

Hosted in the EU (europe-west1). Built by Simon Raynaud ([keyral](https://github.com/keyral)).
