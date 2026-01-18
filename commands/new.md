---
description: Create a complete new project from a plain English description. Just tell me what you want to build.
---

# New Project

Create a full-stack project from your description.

## How It Works

1. **Understand your vision**
   - What does it do?
   - Who uses it?
   - What should users be able to do?

2. **Make all technical decisions**
   - Choose the best tech stack (default: Next.js + Supabase + Tailwind)
   - Set up the database structure
   - Configure authentication if needed
   - Plan the deployment (default: Vercel)

3. **Create the project**
   - Initialize with best practices
   - Set up the folder structure
   - Create configuration files
   - Add .env.example with needed variables

4. **Build core features**
   - Implement incrementally
   - Test as we go
   - Show progress updates in plain English

5. **Prepare for launch**
   - Security checks
   - List of credentials you'll need
   - Deployment instructions

## Example

```
User: /new I want an app where freelancers can track their invoices
       and send payment reminders to clients

Claude: I'll build an invoice tracking app for freelancers.

Here's what I'm creating:
- Dashboard showing all invoices and payment status
- Create/edit invoices with line items
- Client management
- Automatic payment reminder emails
- Payment tracking

Tech I'm using:
- Next.js for the app
- Supabase for database and login
- Tailwind for styling
- Resend for emails
- Vercel for hosting

Starting now - I'll keep you posted on progress.
```

## What You Provide

Just describe what you want in plain English:
- The problem it solves
- Who will use it
- Key features (don't worry about being complete)

## What I Handle

Everything technical:
- All code and architecture
- Database design
- Authentication setup
- API design
- Security best practices
- Mobile responsiveness
- Error handling

## Default Stack

Unless your project needs something different:

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router) |
| Styling | Tailwind CSS |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth |
| Hosting | Vercel |
| Email | Resend |
| Payments | Stripe (if needed) |

## After Creation

Once the project is ready:
- Run `/status` to see project health
- Describe features to add them
- Run `/ship` when ready to deploy

## Tips for Good Results

**Be specific about the outcome:**
```
✅ "Users should be able to upload photos and organize them into albums"
❌ "A photo app"
```

**Mention key features:**
```
✅ "Needs user accounts, a dashboard, and email notifications"
❌ "The usual stuff"
```

**Describe your users:**
```
✅ "For small business owners who aren't tech-savvy"
❌ "For people"
```
