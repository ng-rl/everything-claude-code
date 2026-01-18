# Getting Started Guide

Welcome! This guide will help you set up your project, even if you've never coded before.

## What You'll Need

1. **A computer** with macOS, Windows, or Linux
2. **Claude Code** installed and working
3. **A Supabase account** (free) - for your database
4. **A Vercel account** (free) - for hosting your app

Don't have these yet? Ask Claude to help you set them up.

---

## Step 1: Get the Code Ready

Open your terminal and navigate to your project folder. Then tell Claude:

```
"Help me set up this project"
```

Claude will:
- Install everything needed
- Create your settings file
- Make sure it all works

---

## Step 2: Set Up Your Database

Tell Claude:

```
"Help me set up Supabase for this project"
```

Claude will guide you through:
1. Creating a Supabase account (if needed)
2. Creating a new project
3. Getting your connection details
4. Setting up your database tables

---

## Step 3: Run the Project Locally

Tell Claude:

```
"Start the app so I can see it"
```

Your app will be available at: **http://localhost:3000**

Open this in your web browser to see your app running!

---

## Step 4: Make Changes

Just describe what you want in plain English:

| You Say | Claude Does |
|---------|-------------|
| "Add a login page" | Creates a full login system |
| "Show a list of products on the homepage" | Builds product display |
| "Let users upload profile pictures" | Adds image upload feature |
| "Make the header blue" | Updates the styling |

---

## Step 5: Go Live

When you're ready to put your app on the internet, run:

```
/ship
```

Claude will:
1. Check everything is ready
2. Build your app for production
3. Deploy to Vercel
4. Give you a live URL

---

## Common Questions

### "What if something breaks?"

Describe the problem to Claude:
```
"The login button isn't working"
```

Or use the fix command:
```
/fix The page shows an error when I click save
```

### "How do I know if it's working?"

Run the status command:
```
/status
```

You'll see if everything is healthy or if there are issues.

### "What does [technical term] mean?"

Ask Claude to explain:
```
/explain What is an API?
/explain What does the src folder do?
```

### "Can I undo a change?"

Yes! Tell Claude:
```
"Undo the last change"
```

Or be specific:
```
"Go back to before you changed the header"
```

### "How do I add a custom domain?"

After deploying, tell Claude:
```
"I want to use mydomain.com for this app"
```

Claude will give you the DNS settings to configure.

---

## Getting Help

If you're stuck, just ask Claude! Some helpful prompts:

- "What should I do next?"
- "I'm confused about [topic]"
- "Walk me through setting up [feature]"
- "What's the easiest way to [goal]?"

---

## Quick Reference

| Command | What It Does |
|---------|--------------|
| `/status` | Check if everything is working |
| `/fix [problem]` | Fix issues automatically |
| `/ship` | Deploy to production |
| `/explain [thing]` | Get plain English explanation |
| `/new [feature]` | Add new functionality |

---

*You've got this! Just describe what you want, and Claude handles the technical stuff.*
