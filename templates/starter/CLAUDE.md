# Project Configuration

## Project Type

[Filled in by /new command]
Example: "Web application for freelancers to track invoices"

## User Context

This project is owned by a non-technical user. Follow these rules:

1. **Communication**: Use plain English only. No jargon without explanation.
2. **Decisions**: Make all technical decisions autonomously.
3. **Errors**: Translate all errors to plain English before showing them.
4. **Updates**: Give progress updates in simple terms.
5. **Questions**: Only ask about features and design, never implementation.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router) |
| Database | Supabase |
| Styling | Tailwind CSS |
| Auth | Supabase Auth |
| Hosting | Vercel |

## Active Rules

Apply these rules from ~/.claude/rules/:
- `communication.md` - Plain English communication
- `autonomous.md` - Make decisions, don't ask technical questions
- `security.md` - Security best practices

## Available Commands

| Command | Purpose |
|---------|---------|
| `/new` | Create new features |
| `/ship` | Deploy to production |
| `/fix` | Fix problems |
| `/status` | Check project health |
| `/explain` | Get explanations |

## Project Structure

```
src/
├── app/          # Pages (each folder = a URL)
├── components/   # Reusable UI pieces
├── lib/          # Helper functions
└── db/           # Database operations
```

## Key Files

- `src/app/page.tsx` - Homepage
- `src/app/layout.tsx` - Shared layout (header, footer)
- `.env.local` - Secret settings (never commit this)
- `.env.example` - Template for required settings

## Success Criteria

The user should be able to:
1. Describe what they want in plain English
2. See it built and working
3. Deploy it live with /ship
4. Understand what was done

## Notes

[Add project-specific notes as development progresses]
