# ⚡ Quick Start Guide

Get up and running in 10 minutes!

## Prerequisites Check

```bash
node --version    # Should be v18.0.0 or higher
npm --version     # Should be 8.0.0 or higher
```

## Installation (5 minutes)

```bash
# 1. Install dependencies
npm install
# or use pnpm (faster)
npm install -g pnpm
pnpm install

# 2. Create environment file
copy .env.example .env.local    # Windows
cp .env.example .env.local      # Mac/Linux

# 3. Generate types
npm run typegen

# 4. Import sample data
npx sanity dataset import sample-data.ndjson production
```

## Environment Variables (5 minutes)

Open `.env.local` and fill in these values:

### 1. Sanity (Required)
- Go to [sanity.io/manage](https://www.sanity.io/manage)
- Create project → Copy Project ID, Dataset, Org ID
- API tab → Create token with "Editor" permissions

```bash
NEXT_PUBLIC_SANITY_PROJECT_ID=your_project_id
NEXT_PUBLIC_SANITY_DATASET=production
NEXT_PUBLIC_SANITY_ORG_ID=your_org_id
SANITY_API_WRITE_TOKEN=your_token
```

### 2. Clerk (Required)
- Go to [dashboard.clerk.com](https://dashboard.clerk.com/)
- Create application → Copy keys

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

### 3. Stripe (Required)
- Go to [dashboard.stripe.com/apikeys](https://dashboard.stripe.com/apikeys)
- Copy Secret key (test mode)

```bash
STRIPE_SECRET_KEY=sk_test_...
```

### 4. Stripe Webhook (Optional for now)
```bash
# Run this in a separate terminal:
stripe listen --forward-to localhost:3000/api/webhooks/stripe
# Copy the webhook secret it shows

STRIPE_WEBHOOK_SECRET=whsec_...
```

### 5. Vercel AI Gateway (Required)
- Go to [vercel.com](https://vercel.com/) → AI Gateway
- Create API key

```bash
AI_GATEWAY_API_KEY=your_key
```

## Run the App

```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000)

## Test It Works

1. ✅ Homepage shows products
2. ✅ Can add items to cart
3. ✅ Can sign in (click "Sign In")
4. ✅ AI chat responds (click chat icon)
5. ✅ Admin dashboard works ([/admin](http://localhost:3000/admin))

## Common Commands

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run typegen      # Regenerate Sanity types
npm run lint         # Check code quality
npm run format       # Format code
```

## Troubleshooting

### "Module not found"
```bash
rm -rf node_modules
npm install
```

### "Invalid API key"
- Restart dev server after changing `.env.local`
- Check for typos in environment variables

### Port 3000 in use
```bash
npm run dev -- -p 3001
```

### Types out of sync
```bash
npm run typegen
```

## Next Steps

- Read [SETUP.md](./SETUP.md) for detailed explanations
- Customize products in Sanity Studio at [/studio](http://localhost:3000/studio)
- Test checkout with Stripe test card: `4242 4242 4242 4242`
- Deploy to Vercel (see README.md)

## Need Help?

- Check browser console (F12) for errors
- Check terminal for server errors
- See [SETUP.md](./SETUP.md) for detailed troubleshooting
- Read the [README.md](./README.md) for architecture details

---

**Ready to build?** Start customizing in `app/` and `components/` directories!
