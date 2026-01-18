---
description: Deploy your project to production. I handle all the technical deployment steps and tell you what's needed.
---

# Ship

Deploy your project to production with one command.

## What Happens

### 1. Pre-Flight Checks

I verify everything is ready:
- Does the project build? ✓/✗
- Do tests pass? ✓/✗
- Any security issues? ✓/✗
- Environment variables listed? ✓/✗

If anything fails, I'll fix it or explain what's needed.

### 2. Build for Production

- Compile and optimize the code
- Fix any build errors automatically
- Prepare assets for fast loading

### 3. Deploy

With your confirmation:
- Push to hosting platform (Vercel by default)
- Set up environment variables
- Configure domain if needed

### 4. Verify

After deployment:
- Check the site is live
- Test key functionality
- Report status in plain English

## Example

```
User: /ship

Claude: Running pre-flight checks...

PRE-FLIGHT REPORT
─────────────────
Build:      ✓ Passes
Tests:      ✓ 12 of 12 passing
Security:   ✓ No issues found
Env vars:   ⚠ Need 2 values (see below)

NEEDED FROM YOU:
1. SUPABASE_URL - Get from Supabase dashboard > Settings > API
2. STRIPE_SECRET_KEY - Get from Stripe dashboard > Developers > API keys

Once you add these to Vercel, I'll complete the deployment.

[After user provides or confirms]

DEPLOYED! 🚀

Your app is live at: https://your-app.vercel.app

Verified:
- Homepage loads ✓
- Login works ✓
- Database connected ✓

Next steps:
- Set up your custom domain (optional)
- Share the link!
```

## Deployment Targets

| Platform | Best For |
|----------|----------|
| Vercel (default) | Next.js apps, fast setup |
| Railway | Apps needing background jobs |
| Supabase | Database and auth (auto-configured) |

## Environment Variables

I'll tell you exactly what's needed:
- Which variables are missing
- Where to get each value
- Step-by-step instructions

## If Something Fails

I handle common issues automatically:
- Build errors → Fix and retry
- Missing dependencies → Install them
- Type errors → Correct the code

For issues I can't fix automatically, I'll explain:
- What went wrong (in plain English)
- What you need to do
- How to verify it's resolved

## After Deployment

Your app is live! You can:
- Share the URL with users
- Set up a custom domain
- Continue adding features (just describe what you want)
- Run `/ship` again after changes to update

## Custom Domains

After initial deployment, tell me if you want a custom domain:
```
"Use invoices.mybusiness.com for this app"
```

I'll provide the DNS settings to configure.
