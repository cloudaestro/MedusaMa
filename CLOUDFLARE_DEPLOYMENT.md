# Cloudflare Storefront Deployment

The MedusaMa storefront is configured for Cloudflare Workers with the official
OpenNext adapter. This gives the storefront a permanent free `workers.dev`
hostname while keeping the Medusa backend as a separate self-hosted service.

Current deployed storefront:

```txt
https://medusama-storefront.just4myacademic.workers.dev/us/store
```

## Important architecture note

Cloudflare Workers can host the Next.js storefront, but they do not replace the
self-hosted Medusa backend, Postgres, Redis, or worker process. The backend still
needs an always-on host and a stable HTTPS URL. Cloudflare Tunnel can expose that
backend, but published applications require a domain on Cloudflare.

## Required Cloudflare build variables

Set these in Cloudflare Workers Builds or in your deployment environment:

```sh
MEDUSA_BACKEND_URL=https://api.example.com
NEXT_PUBLIC_BASE_URL=https://medusama-storefront.<workers-subdomain>.workers.dev
NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY=pk_...
NEXT_PUBLIC_DEFAULT_REGION=us
REVALIDATE_SECRET=<strong-secret>
```

Stripe values are only needed after Stripe is enabled on the backend:

```sh
NEXT_PUBLIC_STRIPE_KEY=pk_live_or_test_...
NEXT_PUBLIC_MEDUSA_PAYMENTS_PUBLISHABLE_KEY=
NEXT_PUBLIC_MEDUSA_PAYMENTS_ACCOUNT_ID=
```

## Local Cloudflare preview

Copy `.dev.vars.example` to `.dev.vars`, fill the values, then run:

```sh
yarn preview:cloudflare
```

## Deploy

```sh
yarn deploy:cloudflare
```

The deployment target is configured in `wrangler.jsonc` and will publish to a
permanent Workers URL similar to:

```txt
https://medusama-storefront.<workers-subdomain>.workers.dev
```

Wrangler requires Node.js 22 or newer.

## Backend options

For a real production launch, use one of these:

- A VPS/container host running `MedusaMa-backend/docker-compose.production.yml`.
- A Cloudflare Tunnel public hostname after `basehatch.com` nameservers are fixed.
- Managed Postgres/Redis plus a Node host for the Medusa server and worker.

Temporary `trycloudflare.com` quick tunnels are only for preview and should not
be used as the permanent backend URL.
