# Boom Warehouse

Custom WooCommerce storefront for Boom Warehouse, a Cleveland-area store selling new, refurbished, and open-box electronics and appliances, with Acima lease-to-own financing.

**Status:** built March 2026; last change March 22, 2026. This repo holds the custom theme, setup scripts, automation, and tests. The store itself runs on WordPress at the host (boomwarehouse.com).

**Stack:** WordPress 6 and WooCommerce 9, custom PHP theme, Stripe and Acima payments, ATUM inventory, Yoast SEO, Wordfence, Cloudflare (DNS and R2 for images), n8n automation in Docker, Playwright end-to-end tests. Hosted on Hostinger.

## What's here

| Path | What it is |
|---|---|
| `wp-content/themes/boom-warehouse/` | The custom theme: styles, `functions.php`, includes, template parts, WooCommerce template overrides, assets |
| `scripts/` | WP-CLI scripts. `wp-master-setup.sh` runs the full store setup (WooCommerce, payments, tax, shipping, inventory, security, SEO); `deploy-theme.sh` ships the theme |
| `n8n/` | n8n automation: Docker compose file and exported workflows |
| `data/` | CSV import templates for products |
| `tests/` | Playwright end-to-end tests |
| `docs/` | Launch steps, Hostinger deployment, Cloudflare DNS setup, and the store owner's manual |
| `PRD.md` | Product requirements |
| `AGENTS.md` | Working rules for coding agents on this repo |

## Set up the store (on the host, with WP-CLI)

```bash
bash scripts/wp-master-setup.sh
```

Each step also has its own script in `scripts/` (for example `wp-configure-stripe.sh`, `wp-configure-acima.sh`, `wp-configure-tax.sh`) if you need to rerun one piece.

## Deploy theme changes

```bash
./scripts/deploy-theme.sh production
```

## Test

```bash
cd tests && npx playwright test
```

## Run n8n locally

Set `N8N_USER` and `N8N_PASSWORD` first; the compose file falls back to a default password otherwise.

```bash
docker compose up -d   # http://localhost:5678
```

The production n8n config is in `n8n/docker-compose.yml`.

## Rules

- Mobile first: check 375px, 768px, and 1024px
- No secrets in code; environment variables only
- Conventional commits (`feat:`, `fix:`, `chore:`)
- JSON-LD structured data on product pages

Built by Brian Perkins.
