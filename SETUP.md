# 🚀 Complete Setup Guide - AI E-commerce Platform

This guide will walk you through setting up this AI-powered e-commerce platform from scratch. Whether you're a beginner or experienced developer, follow these steps to get everything running.

---

## 📋 Table of Contents

1. [What Is This Project?](#what-is-this-project)
2. [Architecture Overview](#architecture-overview)
3. [Prerequisites](#prerequisites)
4. [Installation Steps](#installation-steps)
5. [Service Configuration](#service-configuration)
6. [Running the Application](#running-the-application)
7. [Project Structure](#project-structure)
8. [How Everything Works](#how-everything-works)
9. [Troubleshooting](#troubleshooting)
10. [Next Steps](#next-steps)

---

## 🎯 What Is This Project?

This is a **full-stack e-commerce platform** for selling furniture with these key features:

- **AI Shopping Assistant** - Chat with Claude AI to find products, check prices, and track orders
- **Real-time Updates** - Product changes appear instantly without page refresh
- **Secure Payments** - Stripe integration for checkout
- **Admin Dashboard** - Manage products, orders, and inventory with AI insights
- **User Authentication** - Sign in with Clerk to track orders

### Tech Stack

| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React framework with App Router |
| **Sanity CMS** | Headless CMS for products, orders, and content |
| **Clerk** | User authentication and management |
| **Stripe** | Payment processing |
| **Vercel AI SDK** | AI agent framework with Claude integration |
| **Tailwind CSS v4** | Styling and UI components |
| **Zustand** | State management for shopping cart |
| **TypeScript** | Type safety throughout the app |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        USER BROWSER                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Shopping   │  │  AI Chat     │  │    Admin     │      │
│  │   Interface  │  │  Assistant   │  │  Dashboard   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    NEXT.JS APPLICATION                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Server     │  │   API        │  │   Server     │      │
│  │  Components  │  │   Routes     │  │   Actions    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
         ↓                  ↓                    ↓
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│  Sanity CMS    │  │  Clerk Auth    │  │  Stripe API    │
│  (Database)    │  │  (Users)       │  │  (Payments)    │
└────────────────┘  └────────────────┘  └────────────────┘
         ↓
┌────────────────┐
│  Vercel AI     │
│  Gateway       │
│  (Claude AI)   │
└────────────────┘
```

### How Data Flows

1. **User browses products** → Next.js fetches from Sanity CMS → Displays with real-time updates
2. **User adds to cart** → Zustand stores in browser localStorage → Persists across sessions
3. **User checks out** → Stripe processes payment → Webhook creates order in Sanity
4. **User chats with AI** → Clerk provides user context → AI searches Sanity → Returns results
5. **Admin edits product** → Sanity App SDK updates → Real-time sync to all users

---

## ✅ Prerequisites

Before starting, make sure you have:

### Required Software

- **Node.js 18 or higher** - [Download here](https://nodejs.org/)
  - Check version: `node --version`
  - Should show v18.0.0 or higher

- **npm** (comes with Node.js) or **pnpm** (recommended)
  - Check npm: `npm --version`
  - Install pnpm: `npm install -g pnpm`

- **Git** - [Download here](https://git-scm.com/)
  - Check version: `git --version`

### Required Accounts (All Free Tiers Available)

1. **Sanity** - [Sign up here](https://www.sanity.io/sonny)
   - Headless CMS for storing products and orders
   - Free tier: Unlimited documents, 3 users

2. **Clerk** - [Sign up here](https://go.clerk.com/uc48FAP)
   - User authentication and management
   - Free tier: 10,000 monthly active users

3. **Stripe** - [Sign up here](https://stripe.com/)
   - Payment processing
   - Test mode available (no real charges)

4. **Vercel** - [Sign up here](https://vercel.com/)
   - For AI Gateway access
   - Free tier available

### Optional Tools

- **Stripe CLI** - For testing webhooks locally
  - [Installation guide](https://stripe.com/docs/stripe-cli)

---

## 📦 Installation Steps

### Step 1: Clone or Extract the Project

If you have a zip file:
```bash
# Extract the zip file to your desired location
# Navigate to the extracted folder
cd ecommerce-ai-nextjs-16-sanity-clerk-agentkit-stripe-checkout-vercel-ai-agents-main
```

If cloning from Git:
```bash
git clone <repository-url>
cd ecommerce-ai-nextjs-16-sanity-clerk-agentkit-stripe-checkout-vercel-ai-agents-main
```

### Step 2: Install Dependencies

You can use either **npm** or **pnpm** (pnpm is faster):

**Using npm:**
```bash
npm install
```

**Using pnpm (recommended):**
```bash
# Install pnpm globally if you haven't
npm install -g pnpm

# Install dependencies
pnpm install
```

This will install all required packages (~500MB). It may take 2-5 minutes depending on your internet speed.

### Step 3: Create Environment File

Copy the example environment file:

```bash
# Windows (Command Prompt)
copy .env.example .env.local

# Windows (PowerShell)
Copy-Item .env.example .env.local

# Mac/Linux
cp .env.example .env.local
```

Now you have a `.env.local` file that you'll fill in with your API keys.

---

## 🔧 Service Configuration

Now let's set up each service and get the required API keys.

### 1. Sanity CMS Setup

Sanity is your database where products, orders, and customers are stored.

#### Create Sanity Project

1. Go to [sanity.io/manage](https://www.sanity.io/manage)
2. Click **"Create project"**
3. Choose a project name (e.g., "My Furniture Store")
4. Select **"Production"** dataset
5. Click **"Create project"**

#### Get Sanity Credentials

After creating the project:

1. **Project ID**: Copy from the project dashboard
2. **Dataset**: Usually `production`
3. **Organization ID**: Found in project settings

#### Create API Token

1. In your Sanity project, go to **API** tab
2. Click **"Add API token"**
3. Name it: `Next.js App`
4. Permissions: Select **"Editor"**
5. Click **"Create"**
6. Copy the token (you won't see it again!)

#### Update .env.local

```bash
NEXT_PUBLIC_SANITY_PROJECT_ID=abc123xyz    # Your project ID
NEXT_PUBLIC_SANITY_DATASET=production      # Your dataset name
NEXT_PUBLIC_SANITY_ORG_ID=org_xyz123       # Your organization ID
SANITY_API_WRITE_TOKEN=sk...               # Your API token
```

### 2. Clerk Authentication Setup

Clerk handles user sign-in, sign-up, and session management.

#### Create Clerk Application

1. Go to [dashboard.clerk.com](https://dashboard.clerk.com/)
2. Click **"Create application"**
3. Name it: "Furniture Store"
4. Choose sign-in options (Email, Google, etc.)
5. Click **"Create application"**

#### Get Clerk Keys

1. In your Clerk dashboard, go to **API Keys**
2. Copy both keys:
   - **Publishable Key** (starts with `pk_test_`)
   - **Secret Key** (starts with `sk_test_`)

#### Update .env.local

```bash
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
```

#### Configure Allowed URLs (Important!)

1. In Clerk dashboard, go to **Paths**
2. Add these URLs:
   - Sign-in URL: `/sign-in`
   - Sign-up URL: `/sign-up`
   - After sign-in: `/`
   - After sign-up: `/`

### 3. Stripe Payment Setup

Stripe processes payments and sends webhooks when orders are completed.

#### Get Stripe Keys

1. Go to [dashboard.stripe.com](https://dashboard.stripe.com/)
2. Make sure you're in **Test mode** (toggle in top right)
3. Go to **Developers** → **API keys**
4. Copy the **Secret key** (starts with `sk_test_`)

#### Update .env.local

```bash
STRIPE_SECRET_KEY=sk_test_...
```

#### Setup Webhook (For Local Development)

Webhooks notify your app when a payment succeeds.

**Option A: Using Stripe CLI (Recommended)**

1. Install Stripe CLI: [Installation guide](https://stripe.com/docs/stripe-cli)
2. Login to Stripe:
   ```bash
   stripe login
   ```
3. Start webhook forwarding:
   ```bash
   stripe listen --forward-to localhost:3000/api/webhooks/stripe
   ```
4. Copy the webhook signing secret (starts with `whsec_`)
5. Add to `.env.local`:
   ```bash
   STRIPE_WEBHOOK_SECRET=whsec_...
   ```

**Option B: Skip for Now**

You can skip webhooks initially. Orders won't be created automatically, but you can test other features.

### 4. Vercel AI Gateway Setup

The AI Gateway provides access to Claude AI for the shopping assistant.

#### Get AI Gateway Key

1. Go to [vercel.com](https://vercel.com/)
2. Navigate to your dashboard
3. Go to **AI** → **AI Gateway**
4. Click **"Create API Key"**
5. Copy the key

#### Update .env.local

```bash
AI_GATEWAY_API_KEY=your_gateway_key_here
```

### Final .env.local Check

Your `.env.local` should now look like this:

```bash
# Sanity
NEXT_PUBLIC_SANITY_PROJECT_ID=abc123xyz
NEXT_PUBLIC_SANITY_DATASET=production
NEXT_PUBLIC_SANITY_ORG_ID=org_xyz123
SANITY_API_WRITE_TOKEN=sk...

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Vercel
AI_GATEWAY_API_KEY=your_gateway_key_here
```

---

## 🎬 Running the Application

### Step 1: Generate TypeScript Types

This creates type definitions from your Sanity schema:

```bash
# Using npm
npm run typegen

# Using pnpm
pnpm typegen
```

You should see: `✓ Generated TypeScript types`

### Step 2: Import Sample Data

Load sample furniture products into Sanity:

```bash
npx sanity dataset import sample-data.ndjson production
```

This imports ~20 furniture products with images.

### Step 3: Start Development Server

```bash
# Using npm
npm run dev

# Using pnpm
pnpm dev
```

You should see:
```
▲ Next.js 16.0.7
- Local:        http://localhost:3000
- Ready in 2.5s
```

### Step 4: Open the Application

Open your browser and go to:

- **Main Store**: [http://localhost:3000](http://localhost:3000)
- **Admin Dashboard**: [http://localhost:3000/admin](http://localhost:3000/admin)
- **Sanity Studio**: [http://localhost:3000/studio](http://localhost:3000/studio)

### Step 5: Test the Features

1. **Browse Products** - You should see furniture items
2. **Add to Cart** - Click "Add to Cart" on any product
3. **Sign In** - Click "Sign In" to create an account
4. **Chat with AI** - Click the chat icon and ask "Show me oak chairs"
5. **Admin Dashboard** - Go to `/admin` to see inventory and orders

---

## 📁 Project Structure

```
ecommerce-ai-nextjs-16-sanity-clerk-agentkit-stripe-checkout-vercel-ai-agents-main/
│
├── app/                          # Next.js App Router
│   ├── (app)/                    # Customer-facing pages
│   │   ├── page.tsx              # Homepage with products
│   │   ├── products/             # Product listing and details
│   │   ├── cart/                 # Shopping cart page
│   │   └── orders/               # Order history (auth required)
│   │
│   ├── (admin)/admin/            # Admin dashboard
│   │   ├── page.tsx              # Dashboard with AI insights
│   │   ├── inventory/            # Product management
│   │   └── orders/               # Order management
│   │
│   ├── api/                      # API routes
│   │   ├── chat/                 # AI chat endpoint
│   │   └── webhooks/stripe/      # Stripe webhook handler
│   │
│   ├── studio/                   # Embedded Sanity Studio
│   ├── globals.css               # Global styles
│   └── layout.tsx                # Root layout with providers
│
├── components/                   # React components
│   ├── app/                      # Customer UI components
│   │   ├── product-card.tsx      # Product display card
│   │   ├── cart-button.tsx       # Cart icon with count
│   │   └── ai-chat.tsx           # AI assistant interface
│   │
│   ├── admin/                    # Admin UI components
│   │   ├── dashboard-stats.tsx   # Sales metrics
│   │   └── inventory-table.tsx   # Product list
│   │
│   └── ui/                       # Reusable UI components (shadcn)
│       ├── button.tsx
│       ├── dialog.tsx
│       └── ...
│
├── lib/                          # Utility functions and logic
│   ├── ai/                       # AI agent configuration
│   │   ├── shopping-agent.ts     # Main AI agent setup
│   │   └── tools/                # AI tools
│   │       ├── search-products.ts
│   │       └── get-my-orders.ts
│   │
│   ├── sanity/                   # Sanity client and queries
│   │   ├── client.ts             # Sanity client setup
│   │   ├── queries/              # GROQ queries
│   │   └── live.ts               # Real-time configuration
│   │
│   ├── store/                    # Zustand state management
│   │   └── cart-store.ts         # Shopping cart state
│   │
│   ├── actions/                  # Server actions
│   │   └── stripe.ts             # Stripe checkout logic
│   │
│   └── utils.ts                  # Helper functions
│
├── sanity/                       # Sanity CMS configuration
│   ├── schemaTypes/              # Content schemas
│   │   ├── product.ts            # Product schema
│   │   ├── order.ts              # Order schema
│   │   ├── category.ts           # Category schema
│   │   └── customer.ts           # Customer schema
│   │
│   ├── lib/                      # Sanity utilities
│   └── structure.ts              # Studio structure
│
├── public/                       # Static assets
│   └── images/
│
├── .env.local                    # Environment variables (YOU CREATE THIS)
├── .env.example                  # Environment template
├── package.json                  # Dependencies and scripts
├── next.config.ts                # Next.js configuration
├── sanity.config.ts              # Sanity Studio configuration
├── tsconfig.json                 # TypeScript configuration
└── tailwind.config.ts            # Tailwind CSS configuration
```

---

## 🔍 How Everything Works

### 1. Product Display Flow

```
User visits homepage
    ↓
Next.js Server Component fetches products from Sanity
    ↓
GROQ query: *[_type == "product" && stock > 0]
    ↓
Sanity returns product data with images
    ↓
ProductCard components render with real-time updates
    ↓
User sees products with live stock counts
```

**Key Files:**
- `app/(app)/page.tsx` - Homepage
- `lib/sanity/queries/products.ts` - Product queries
- `components/app/product-card.tsx` - Product display

### 2. Shopping Cart Flow

```
User clicks "Add to Cart"
    ↓
Zustand store updates cart state
    ↓
Cart saved to localStorage (persists across sessions)
    ↓
Cart icon updates with item count
    ↓
User can view cart at /cart
    ↓
Cart validates stock availability in real-time
```

**Key Files:**
- `lib/store/cart-store.ts` - Cart state management
- `components/app/cart-button.tsx` - Cart UI
- `app/(app)/cart/page.tsx` - Cart page

### 3. Checkout and Payment Flow

```
User clicks "Checkout" in cart
    ↓
Server Action creates Stripe Checkout Session
    ↓
User redirected to Stripe payment page
    ↓
User enters payment details
    ↓
Stripe processes payment
    ↓
Stripe sends webhook to /api/webhooks/stripe
    ↓
Webhook handler creates Order in Sanity
    ↓
Stock quantities updated automatically
    ↓
User redirected to success page
```

**Key Files:**
- `lib/actions/stripe.ts` - Checkout session creation
- `app/api/webhooks/stripe/route.ts` - Webhook handler
- `sanity/schemaTypes/order.ts` - Order schema

### 4. AI Shopping Assistant Flow

```
User types message in chat
    ↓
Message sent to /api/chat endpoint
    ↓
Clerk provides user authentication context
    ↓
AI Agent (Claude) receives message + user context
    ↓
AI decides which tool to use:
  - searchProducts: Find furniture by criteria
  - getMyOrders: Fetch user's order history (auth required)
    ↓
Tool executes GROQ query against Sanity
    ↓
Results returned to AI
    ↓
AI generates natural language response
    ↓
Response streamed back to user with product cards
```

**Key Files:**
- `app/api/chat/route.ts` - Chat API endpoint
- `lib/ai/shopping-agent.ts` - AI agent configuration
- `lib/ai/tools/search-products.ts` - Product search tool
- `lib/ai/tools/get-my-orders.ts` - Order tracking tool

### 5. Admin Dashboard Flow

```
Admin visits /admin
    ↓
Sanity App SDK fetches all products and orders
    ↓
AI analyzes data for insights:
  - Low stock alerts
  - Sales trends
  - Unfulfilled orders
    ↓
Dashboard displays metrics and recommendations
    ↓
Admin can:
  - Create new products
  - Edit existing products
  - Update order status
  - View AI-powered insights
    ↓
Changes sync in real-time to customer view
```

**Key Files:**
- `app/(admin)/admin/page.tsx` - Dashboard
- `components/admin/dashboard-stats.tsx` - Metrics
- `lib/ai/admin-insights.ts` - AI analysis

### 6. Real-time Updates

```
Admin updates product in Sanity Studio
    ↓
Sanity broadcasts change via Live API
    ↓
SanityLive provider receives update
    ↓
React components re-render automatically
    ↓
All users see updated data instantly (no refresh needed)
```

**Key Files:**
- `sanity/lib/live.ts` - Live configuration
- `components/providers/sanity-live-provider.tsx` - Provider

---

## 🐛 Troubleshooting

### Common Issues and Solutions

#### 1. "Module not found" errors

**Problem:** Missing dependencies

**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules
npm install
# or
pnpm install
```

#### 2. "Invalid API key" errors

**Problem:** Environment variables not loaded

**Solution:**
- Make sure `.env.local` exists (not `.env`)
- Restart the dev server after changing `.env.local`
- Check for typos in variable names
- Ensure no extra spaces around `=` signs

#### 3. Sanity CORS errors

**Problem:** Domain not allowed in Sanity

**Solution:**
1. Go to [sanity.io/manage](https://www.sanity.io/manage)
2. Select your project
3. Go to **API** → **CORS Origins**
4. Add `http://localhost:3000`

#### 4. Clerk authentication not working

**Problem:** Middleware not configured

**Solution:**
- Check that `middleware.ts` exists in root
- Verify Clerk keys in `.env.local`
- Clear browser cookies and try again

#### 5. Stripe webhook not receiving events

**Problem:** Webhook secret mismatch

**Solution:**
```bash
# Make sure Stripe CLI is running
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# Copy the webhook secret it displays
# Update STRIPE_WEBHOOK_SECRET in .env.local
# Restart dev server
```

#### 6. AI chat not responding

**Problem:** AI Gateway key invalid or missing

**Solution:**
- Verify `AI_GATEWAY_API_KEY` in `.env.local`
- Check Vercel dashboard for valid key
- Ensure you have credits/quota available

#### 7. Images not loading

**Problem:** Image domains not configured

**Solution:**
- Check `next.config.ts` includes `cdn.sanity.io`
- Restart dev server after config changes

#### 8. TypeScript errors

**Problem:** Types out of sync with Sanity schema

**Solution:**
```bash
# Regenerate types
npm run typegen
# or
pnpm typegen
```

#### 9. Port 3000 already in use

**Problem:** Another app using port 3000

**Solution:**
```bash
# Use a different port
npm run dev -- -p 3001
# or
pnpm dev -p 3001
```

#### 10. Build errors

**Problem:** Type errors or missing dependencies

**Solution:**
```bash
# Check for type errors
npm run typecheck

# Try building
npm run build

# Fix any errors shown
```

---

## 🎯 Next Steps

### Testing the Application

1. **Create a test account**
   - Click "Sign In" → "Sign Up"
   - Use a test email

2. **Test shopping flow**
   - Browse products
   - Add items to cart
   - Go through checkout (use Stripe test card: `4242 4242 4242 4242`)

3. **Test AI assistant**
   - Click chat icon
   - Try: "Show me oak chairs under £500"
   - Try: "What are my orders?" (requires sign-in)

4. **Test admin dashboard**
   - Go to `/admin`
   - View AI insights
   - Edit a product
   - See changes reflect immediately on main site

### Customization Ideas

1. **Change AI model**
   - Edit `lib/ai/shopping-agent.ts`
   - Replace `claude-sonnet-4.5` with `gpt-4` or other models

2. **Add more product fields**
   - Edit `sanity/schemaTypes/product.ts`
   - Run `pnpm typegen` to update types

3. **Customize styling**
   - Edit `app/globals.css` for global styles
   - Modify Tailwind classes in components

4. **Add email notifications**
   - Integrate Resend or SendGrid
   - Send order confirmations

### Learning Resources

- **Next.js Docs**: [nextjs.org/docs](https://nextjs.org/docs)
- **Sanity Docs**: [sanity.io/docs](https://www.sanity.io/docs)
- **Clerk Docs**: [clerk.com/docs](https://clerk.com/docs)
- **Stripe Docs**: [stripe.com/docs](https://stripe.com/docs)
- **Vercel AI SDK**: [sdk.vercel.ai](https://sdk.vercel.ai)

---

## 📞 Getting Help

If you're stuck:

1. **Check the console** - Browser DevTools (F12) shows errors
2. **Check terminal** - Server errors appear in your terminal
3. **Read error messages** - They usually tell you what's wrong
4. **Search the error** - Copy error message to Google
5. **Check documentation** - Links provided above

---

## ✅ Setup Checklist

Use this to track your progress:

- [ ] Node.js 18+ installed
- [ ] Project dependencies installed (`npm install` or `pnpm install`)
- [ ] `.env.local` file created
- [ ] Sanity project created
- [ ] Sanity credentials added to `.env.local`
- [ ] Clerk application created
- [ ] Clerk keys added to `.env.local`
- [ ] Stripe account created (test mode)
- [ ] Stripe key added to `.env.local`
- [ ] Stripe CLI installed and running (optional)
- [ ] Vercel AI Gateway key added to `.env.local`
- [ ] Types generated (`npm run typegen`)
- [ ] Sample data imported
- [ ] Dev server running (`npm run dev`)
- [ ] Application opens at `http://localhost:3000`
- [ ] Products visible on homepage
- [ ] Can add items to cart
- [ ] Can sign in with Clerk
- [ ] AI chat responds to messages
- [ ] Admin dashboard accessible at `/admin`

---

## 🎉 You're All Set!

Congratulations! You now have a fully functional AI-powered e-commerce platform running locally.

**What you've built:**
- Modern Next.js 16 application
- Real-time content management with Sanity
- Secure authentication with Clerk
- Payment processing with Stripe
- AI shopping assistant with Claude
- Admin dashboard with AI insights

**Next steps:**
- Customize the design
- Add your own products
- Deploy to production (see README.md for deployment guide)
- Build additional features

Happy coding! 🚀
