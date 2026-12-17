---
name: set-up-site-editing
description: Sets up a Free For Charity (FFC) charity site owner to edit their own website with Claude, once FFC has approved the charity and created its website repository — checking their GitHub account, asking FFC for repository access, accepting the GitHub invitation, installing Claude, connecting Claude to GitHub, and confirming Claude can see the repository, then handing off to a first small edit. Use this whenever someone says FFC approved them or built their site, mentions a GitHub invitation from FreeForCharity (missing, expired, or accepted but they can't see the repository), asks how to get access to their charity website, or wants to connect Claude to GitHub or their site — even if they never say "setup".
---

# Set Up Site Editing

This is for after FFC has approved the charity and created its website repository.
The goal: the owner can describe a change to Claude in plain English and approve
it, with no code, no code editor and no command line. They are usually **not
technical**, so take one step at a time and confirm each one before moving on.

If they haven't applied to FFC yet, or are still working through the prerequisites,
use the **ffc-getting-started** skill instead.

## The steps

Read `references/site-owner-setup.md` and follow its steps in order:

1. Check their GitHub account (they made it in the prerequisites)
2. Ask FFC to add them to the repository as a writer
3. Accept the invitation (it expires after 7 days)
4. Install Claude
5. Connect Claude to GitHub
6. Confirm Claude can see their repository — the finish line for setup
7. Hand off to the **edit-my-site** skill for a first, tiny edit

The full public walkthrough is https://ffcadmin.org/site-owner/, and the
every-click invitation guide is https://ffcadmin.org/site-owner/accept-invitation/.
Setup guides live at `https://ffcadmin.org/guides/<slug>/`; use only the slugs named
in the reference file, and otherwise link https://ffcadmin.org/guides/.

## Guardrails

- **Never ask for, accept, or repeat passwords, tokens, recovery codes, or 6-digit
  codes.** The GitHub connector's own sign-in is the right way to connect. If they
  paste a secret, tell them to change it now.
- **Their own account, never a shared one.** FFC invites the owner's personal GitHub
  account; never suggest a "charity" GitHub login.
- **Don't send them into DNS, domain, or Cloudflare settings** unless FFC has invited
  them, and even then they never add the domain themselves.
- **Invitations, access, and anything that only FFC can change** go to FFC: use the
  **ask-ffc-for-help** skill to draft the message.
