---
description: Describe a problem in plain English and I will diagnose and fix it automatically.
---

# Fix

Diagnose and fix issues from your description.

## How It Works

### 1. Understand the Problem

Tell me:
- What's happening vs what should happen
- When did it start (if you know)
- Any error messages (screenshots welcome)

### 2. Investigate

I'll check:
- Logs and error messages
- Recent changes
- The broken functionality

### 3. Diagnose

I'll explain:
- What's wrong (in simple terms)
- Why it's happening
- How I'll fix it

### 4. Fix

I'll:
- Apply the solution
- Test that it works
- Make sure nothing else broke

### 5. Confirm

You'll get:
- Confirmation it's fixed
- What was changed
- How to verify yourself

## Examples

**Problem with login:**
```
User: /fix The login button isn't doing anything when I click it

Claude: Let me investigate the login...

FOUND IT: The login form wasn't connected to the authentication
service. The button click wasn't triggering the login action.

FIXED: Connected the form to Supabase Auth. The login button
now properly authenticates users.

TEST IT: Try logging in - you should see the dashboard after
entering valid credentials.
```

**Something looks wrong:**
```
User: /fix The homepage is showing a blank white screen

Claude: Checking the homepage...

FOUND IT: A recent change broke how the page loads data.
It was trying to display information before it was ready.

FIXED: Added proper loading handling. The page now shows a
loading spinner while data loads, then displays normally.

TEST IT: Refresh the homepage - you should see your content.
```

**Error message:**
```
User: /fix I'm seeing "Something went wrong" when I try to save

Claude: Investigating the save functionality...

FOUND IT: The database connection settings were incorrect.
The app couldn't reach the database to save your data.

FIXED: Corrected the connection settings. Data now saves
properly to the database.

TEST IT: Try saving again - it should work now.
```

## What to Tell Me

**Helpful:**
- "The X button doesn't work"
- "I see a blank page when I go to Y"
- "Users can't sign up - they get an error"
- "The data isn't saving"
- Screenshot of any error message

**Also fine:**
- "Something's broken"
- "It stopped working"
- "This error keeps appearing" + screenshot

## What I Check

1. **Recent changes** - Did something just break it?
2. **Error logs** - What's the actual error?
3. **Configuration** - Are settings correct?
4. **Dependencies** - Is everything installed?
5. **Database** - Is data flowing correctly?
6. **External services** - Are APIs responding?

## Complex Issues

For tricky problems:
1. I'll explain what I'm investigating
2. Try multiple approaches if needed
3. Keep you updated on progress
4. Escalate only if I truly can't solve it

## After Fixing

I'll tell you:
- What was wrong
- What I changed
- How to verify the fix
- Any follow-up recommendations
