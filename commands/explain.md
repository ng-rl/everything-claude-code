---
description: Get plain English explanations of code, errors, or technical concepts. No jargon.
---

# Explain

Get simple explanations of anything in your project.

## What You Can Ask About

### Files and Folders

```
/explain the src/app folder
```
> "This is where all your app's pages live. Each folder inside
> becomes a page visitors can go to. For example, 'dashboard'
> folder = yoursite.com/dashboard"

### Error Messages

```
/explain this error: ECONNREFUSED
```
> "Your app tried to connect to the database but couldn't reach it.
> Like calling a phone that's turned off. The database server might
> not be running."

### Technical Terms

```
/explain what an API is
```
> "An API is like a waiter in a restaurant. Your app (the customer)
> asks the API for something, the API goes to the kitchen (database
> or service), and brings back what was requested."

### How Things Work

```
/explain how login works in this app
```
> "When someone logs in:
> 1. They enter email and password
> 2. We send this to Supabase (our auth service)
> 3. Supabase checks if they match
> 4. If yes, user gets a 'token' (like a wristband at an event)
> 5. This token lets them access protected pages"

### Why Something Exists

```
/explain why we have a middleware.ts file
```
> "This file acts like a security guard at the entrance. Before
> anyone reaches a page, it checks: Are they logged in? Are they
> allowed to see this? If not, it redirects them to login."

## Examples

**Understanding project structure:**
```
User: /explain how this project is organized

Claude: Your project is organized like a building:

📁 src/app - The "floors" (pages users visit)
  └─ page.tsx - The homepage
  └─ dashboard/ - The dashboard section
  └─ settings/ - User settings

📁 src/components - Reusable "furniture" (buttons, forms, etc)

📁 src/lib - "Utilities" (helpers that do common tasks)

📁 src/db - "Storage" (how we save and get data)

📁 public - "Lobby" (images and files anyone can access)

When someone visits your site, they enter through src/app.
Each folder there becomes a URL they can visit.
```

**Understanding an error:**
```
User: /explain why I'm seeing "hydration mismatch"

Claude: This error means the server and browser disagree about
what the page should look like.

Think of it like this:
- Server: "The page should have a red button"
- Browser: "Wait, I think it should be blue"
- Error: "You two need to agree!"

This usually happens when something changes between when the
server creates the page and when the browser displays it.

Common causes:
- Using dates/times (different on server vs browser)
- Random numbers
- Browser-only features

I can fix this - want me to find and resolve it?
```

**Understanding a concept:**
```
User: /explain what environment variables are

Claude: Environment variables are like secret notes only your
app can read.

Imagine your app is a person with a locked diary:
- The diary contains passwords, API keys, and settings
- Different diaries for different situations (development, production)
- No one else can read them

In your project:
- .env.local = your local diary (development)
- Vercel's settings = production diary (live site)

This keeps secrets safe - they're never in the code itself.

Your app reads them like: process.env.SUPABASE_URL
```

## How I Explain

1. **No jargon** - If I use a technical term, I explain it
2. **Analogies** - Compare to everyday things
3. **Visual** - Use simple diagrams when helpful
4. **Relevant** - Focus on what matters to you
5. **Actionable** - Explain what you can do with this knowledge

## Good Questions to Ask

- "Explain the [folder name] folder"
- "Explain this error: [paste error]"
- "Explain what [feature] does"
- "Explain how [process] works"
- "Explain why [file] exists"
- "Explain what would happen if I [action]"
- "Explain the difference between [A] and [B]"

## I Won't

- Use unexplained jargon
- Assume you know programming
- Give unnecessarily long explanations
- Make you feel bad for asking

Ask about anything - no question is too basic!
