---
name: plan-host-shutdown
description: Plans the safe retirement of a web hosting account or server. Builds an inventory of every site, domain, DNS zone and mailbox on it, sets backup rules, sorts sites by what they need, and works the schedule back from the renewal date. Use this whenever someone wants to cancel, close, downgrade or leave a web host, asks "what's on this server?", "can we cancel our hosting?", "how do we move all our sites?", or is about to delete an old website or hosting plan.
---

# Plan a host shutdown

A host is safe to cancel only when every site on it is **live somewhere else and checked**, or
**deliberately retired by its owner**, and a **verified backup** exists somewhere you control. Until then,
nothing is cancelled or deleted.

You advise and prepare. The person decides. Ask for a clear yes before each step that cancels, deletes,
spends money, or changes live DNS, one step at a time. A yes to one is not a yes to the next.

## 1. Inventory before you copy anything

Make one table for the whole host before any site is rebuilt. Use
[references/inventory-worksheet.md](references/inventory-worksheet.md). The costly surprises come from
columns that were left for later, so fill these first:

- **Who holds the domain registration**, and when it expires. That decides who can change nameservers.
- **Who runs the DNS now**, read from the registry's nameserver list, not from an old spreadsheet. If the
  old host runs the DNS, the domain stops working when the account closes.
- **Where the mail goes.** If mailboxes or forwarding live on the old host, they have to move too.
  Forwarding addresses do not show in public DNS, so ask the owner. A domain with no MX record may still
  receive mail on the web server.
- **How the live site behaves today.** Open it. Note which pages fail and since when. A site that is
  already broken gives you nothing sound to compare a copy with.

Then for each site:

- **Name the platform from the live site**, not from what someone called it. Look for features that need
  a server: forms, search, memberships, shops, calendars, scheduled jobs. Each one is either replaced,
  moved to an outside service, or a reason to keep a real host for that site.
- **Is it hosted here, or only listed here?** A management dashboard often shows sites that live
  elsewhere. Those still lose their updates, uptime checks and backups when it is cancelled.
- **Does anyone use it?** Traffic in the last month tells a live site from a forgotten folder. A
  forgotten folder needs a backup, not a move.
- **Is it all the same page?** A coming-soon or maintenance screen can hide a finished site. List the
  pages through the site's own admin before you believe there is nothing there.
- **Has the owner got other plans?** Ask whether someone else is already building a new site, and read
  recent messages from them before you decide what their site should be.
- **Was the account hacked?** On shared hosting, treat every site on that account as exposed. Copy real
  content from a list of known pages, not everything on the disk.

## 2. Sort the sites

| Group | What it needs |
|---|---|
| Mostly text and pictures | A static copy or rebuild, then review and cutover |
| Needs a server feature | Another host, or an outside service for that feature |
| Redirect only | Rebuild the redirect elsewhere first; it dies with the old host |
| Mail only | Move the mail, then the DNS |
| Nobody wants it | A backup and the owner's written yes to retire it |

Before you use any tool that "sets up" a new site or adds a domain to an account, read what it does to
DNS. Some point the live domain at the new, empty site, or replace the old records with their own, in
their first step. For a domain that has a live website, set up the copy on a preview address instead.

Prove the whole path on **one simple site, end to end**, before you start the rest. When a second site
needs the same manual repair, fix the tool or template instead of the site, then check the sites you
already did.

## 3. Back up, and prove it

- Back up files **and** databases. On a site builder also export contacts, orders, form answers and
  traffic history, because they go when the plan does.
- **Count the backups that arrived against the full list.** Some never come. Find out which mailbox
  receives download links, because links expire.
- **Name each backup by the date of its contents**, and take a fresh one if the site has changed since.
- **Matching size is not proof.** Compare checksums, or open the archive and look for the database.
- **A synced folder is not a backup until it has finished uploading** to the right account.
- Never leave a backup inside the website's public folder.
- Files that no page links to are missing from a copied site. Export the media library separately and let
  the owner decide what to keep.

Backups can hold passwords, payment keys and people's details. Store them where few people can open them,
and never put them in a public repository or paste their contents into a chat.

## 4. Schedule backwards from the renewal date

Write down the renewal date and what it costs, then work back: the last day to cancel, the last cutover,
the last review, the last backup, and the day each approval is needed. If a date will be missed, say so
early. Check whether other things are billed through the same account, such as domains, mail or
certificates.

## 5. The last day

1. **List the host again.** Sites added after the first inventory have no backup.
2. For each site about to be deleted, show one page of proof: what the domain's DNS says now, who serves
   it, page and media counts compared, where its mail goes, and the backup's date against the site's last
   change.
3. Agree how long the old copy stays as a way back. Not the same day, unless the owner says so.
4. Get the yes for that site. Then cancel or delete.
5. Search every DNS zone for the old server's address. SPF records are the ones people forget.

To check a copy, use **review-site-copy**. To move the domain, use **cut-over-dns**. After each move, use
**capture-cutover-lessons** before you start the next.
