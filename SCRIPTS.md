# 📦 Package Scripts Explained

This document explains all the npm/pnpm scripts available in this project.

## Available Scripts

### Development

```bash
npm run dev
# or
pnpm dev
```
**What it does:** Starts the Next.js development server on http://localhost:3000
- Hot reload enabled (changes appear instantly)
- Shows detailed error messages
- Runs in development mode (slower but better debugging)

**When to use:** During development and testing

---

### Production Build

```bash
npm run build
```
**What it does:** Creates an optimized production build
- Compiles TypeScript to JavaScript
- Optimizes images and assets
- Minifies code for faster loading
- Generates static pages where possible

**When to use:** Before deploying to production

---

### Production Server

```bash
npm run start
```
**What it does:** Starts the production server
- Must run `npm run build` first
- Serves the optimized build
- Faster than dev mode

**When to use:** To test production build locally before deployment

---

### Code Quality

```bash
npm run lint
```
**What it does:** Runs Biome linter to check code quality
- Checks for syntax errors
- Enforces code style rules
- Identifies potential bugs

**When to use:** Before committing code

---

```bash
npm run format
```
**What it does:** Automatically formats your code with Biome
- Fixes indentation
- Adds/removes spaces
- Organizes imports
- Makes code consistent

**When to use:** After writing code, before committing

---

### Type Checking

```bash
npm run typecheck
```
**What it does:** Checks TypeScript types without building
- Verifies type safety
- Catches type errors
- Doesn't generate output files

**When to use:** To verify types are correct

---

### Sanity Type Generation

```bash
npm run typegen
```
**What it does:** Generates TypeScript types from Sanity schema
- Extracts schema from `sanity/schemaTypes/`
- Creates `sanity.types.ts` with type definitions
- Ensures type safety when querying Sanity

**When to use:**
- After changing Sanity schemas
- After initial setup
- When types are out of sync

---

## Common Workflows

### Starting Fresh Development

```bash
# 1. Install dependencies
npm install

# 2. Generate types
npm run typegen

# 3. Start dev server
npm run dev
```

### Before Committing Code

```bash
# 1. Format code
npm run format

# 2. Check for errors
npm run lint

# 3. Verify types
npm run typecheck
```

### Preparing for Deployment

```bash
# 1. Run all checks
npm run typecheck
npm run lint

# 2. Build for production
npm run build

# 3. Test production build locally
npm run start
```

### After Changing Sanity Schema

```bash
# 1. Update schema in sanity/schemaTypes/
# 2. Regenerate types
npm run typegen

# 3. Restart dev server
# Press Ctrl+C to stop, then:
npm run dev
```

---

## Troubleshooting Scripts

### Script fails with "command not found"

**Problem:** npm or node not installed

**Solution:**
```bash
# Check installations
node --version
npm --version

# If missing, install Node.js from nodejs.org
```

### "Port 3000 already in use"

**Problem:** Another app is using port 3000

**Solution:**
```bash
# Use a different port
npm run dev -- -p 3001
```

### "Module not found" errors

**Problem:** Dependencies not installed or corrupted

**Solution:**
```bash
# Reinstall dependencies
rm -rf node_modules
npm install
```

### Build fails with type errors

**Problem:** TypeScript types out of sync

**Solution:**
```bash
# Regenerate Sanity types
npm run typegen

# Try building again
npm run build
```

---

## Using pnpm Instead of npm

pnpm is faster and uses less disk space. All commands work the same:

```bash
# Install pnpm
npm install -g pnpm

# Use pnpm instead of npm
pnpm install      # instead of npm install
pnpm dev          # instead of npm run dev
pnpm build        # instead of npm run build
pnpm typegen      # instead of npm run typegen
```

---

## Script Execution Order

Some scripts depend on others. Here's the correct order:

```
1. npm install          (Install dependencies first)
2. npm run typegen      (Generate types before running)
3. npm run dev          (Start development)

For production:
1. npm run typecheck    (Verify types)
2. npm run lint         (Check code quality)
3. npm run build        (Build for production)
4. npm run start        (Run production server)
```

---

## Advanced: Custom Scripts

You can add your own scripts to `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "dev:turbo": "next dev --turbo",     // Faster dev mode
    "clean": "rm -rf .next node_modules", // Clean build
    "test": "jest"                        // Add testing
  }
}
```

---

## Quick Reference

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `npm install` | Install dependencies | First time setup, after pulling changes |
| `npm run dev` | Start dev server | During development |
| `npm run build` | Build for production | Before deployment |
| `npm run start` | Run production server | Test production locally |
| `npm run lint` | Check code quality | Before committing |
| `npm run format` | Format code | After writing code |
| `npm run typecheck` | Verify types | Before committing |
| `npm run typegen` | Generate Sanity types | After schema changes |

---

**Pro Tip:** You can run multiple commands in sequence:

```bash
# Format, lint, and typecheck in one go
npm run format && npm run lint && npm run typecheck
```
