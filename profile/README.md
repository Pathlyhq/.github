# Pathly

**Pathly is an AI agent that tries your website like a customer and warns you, with a picture, when the contact form or the cart breaks.**

Uptime checks tell you the server answered. Pathly finds what must work on your site, replays it in a real Chrome from the EU, and tells you which step broke, with a screenshot. It never pays.

**Price:** €7, €19 or €49 per scenario per month, excluding VAT (every hour, every 15 minutes or every 5 minutes). 14-day trial, no card. 50 pages watched for free.

- **Try it without an account**: [pathlyhq.com/try-flow](https://pathlyhq.com/en/try-flow?utm_source=github&utm_medium=org_profile&utm_campaign=b2d)
- **Developers docs**: [pathlyhq.com/developers](https://pathlyhq.com/en/developers?utm_source=github&utm_medium=org_profile&utm_campaign=b2d) (EN / FR / ES / DE / IT / PT)
- **OpenAPI**: `https://api.pathlyhq.com/public/openapi.json`

## Start here

| | What | Use it for |
|---|---|---|
| **GitHub Action** | [pathly-action](https://github.com/Pathlyhq/pathly-action) · `uses: pathlyhq/pathly-action@v1` | Fail a deploy when a Ping, Flow or Chain is red |
| **CI gate demo** | [pathly-ci-gate-demo](https://github.com/Pathlyhq/pathly-ci-gate-demo) | A minimal workflow you can copy |
| **Terraform** | [terraform-provider-pathly](https://github.com/Pathlyhq/terraform-provider-pathly) · `source = "pathlyhq/pathly"` | Manage checks as code |

GitLab users: templates to include, at [pathly-gitlab-ci](https://github.com/Pathlyhq/pathly-gitlab-ci).

Command line: [`npx @pathly/cli check https://shop.example`](https://www.npmjs.com/package/@pathly/cli). AI assistants: [pathly-mcp](https://github.com/Pathlyhq/pathly-mcp).

## Auth

Create a key in **Settings → Tech → Integrations**, store it as `PATHLY_API_TOKEN` in your CI secrets. Never commit it, never put it in `.tf` files. All clients call `/v1` with `Authorization: Bearer`, `Idempotency-Key` on writes, `Retry-After` on `429`.

Browser journeys are recorded in the app, not in code: credentials must not land in Terraform state or playbooks.

<details>
<summary>Other clients</summary>

These thin clients wrap the same `/v1` API. They are early: pin a version and open an issue if something is missing.

- SDKs: [TypeScript](https://github.com/Pathlyhq/pathly-sdk-typescript) (`npm i @pathly/sdk`) · [Python](https://github.com/Pathlyhq/pathly-sdk-python) (`pip install pathly`) · [Go](https://github.com/Pathlyhq/pathly-sdk-go) · [PHP](https://github.com/Pathlyhq/pathly-sdk-php) (`composer require pathlyhq/sdk`) · [Ruby](https://github.com/Pathlyhq/pathly-sdk-ruby)
- IaC: [Pulumi](https://github.com/Pathlyhq/pathly-pulumi) · [CDKTF](https://github.com/Pathlyhq/pathly-cdktf) · [OpenTofu examples](https://github.com/Pathlyhq/pathly-opentofu) · [Ansible](https://github.com/Pathlyhq/pathly-ansible) · [Spacelift / Env0 / Scalr](https://github.com/Pathlyhq/pathly-iac-platforms)
- Kubernetes: [operator](https://github.com/Pathlyhq/pathly-k8s-operator) · [Crossplane provider](https://github.com/Pathlyhq/pathly-crossplane)
- [Postman collection](https://github.com/Pathlyhq/pathly-postman)

</details>

---

Hosted in the EU (europe-west1).
