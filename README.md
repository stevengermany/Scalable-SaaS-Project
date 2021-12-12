# 🚀⚡️🧑‍💻 *Scalable SAAS template Typescript/Next.js/NextAuth.js/Prisma/Stripe/Tailwindcss/Postgresql* 
 
Focus on what brings value to your customers

## Features
- Authentication with NextAuth.js (Own Your Data ✅)
  - Email with magic link
  - Github 
- Payment with Stripe
  - Stripe checkout
  - Stripe billing portal
  - Stripe webhooks (products / prices are synced)

## Made with
- Typescript
- Next.js
- NextAuth.js
- Prisma
- Postgresql
- Stripe
- Tailwindcss
## Develop

```
# create .env 
cp .env.example .env

# install dependencies
yarn

# Launch pgsql and maildev
yarn docker:start

# migrate and seed the database
yarn prisma:migrate:dev

yarn prisma:seed

# install stripe cli 
https://stripe.com/docs/webhooks/test

stripe login

stripe listen --forward-to http://localhost:3000/api/stripe/webhook

# start server
yarn dev

```