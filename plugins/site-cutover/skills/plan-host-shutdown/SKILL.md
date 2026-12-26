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

**A live domain means the site is in use.** If the domain's DNS answers, treat its site on the old host as
in use until its new home is proven. An error page, no traffic, a note in a spreadsheet or an address that
isn't the host's does not prove a site unused. If a proxy such as Cloudflare hides the host and you can't
tell where the site runs, it is in use: don't delete it.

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
- **Is it in use?** Traffic in the last month proves that it is. No traffic proves nothing while the domain
  is live. Only a folder whose domain is proven to load from somewhere else, or that has no domain, needs a
  backup and not a move.
- **Is it all the same page?** A coming-soon or maintenance screen can hide a finished site. List the
  pages through the site's own admin before you believe there is nothing there.
- **Has the owner got other plans?** Ask whether someone else is already building a new site, and read
  recent messages from them before you decide what their site should be.
- **Was the account hacked?** On shared hosting, treat every site on that account as exposed. Copy real
  content from a list of known pages, not everything on the disk.

### When Cloudflare or another proxy hides the host

Public DNS then shows the proxy's address, which says nothing about where the site runs. Find out like this:

1. **Whose proxy account is it?** If it is yours, open the DNS records there. They hold the real address even
   when the proxy is on. Look for redirect and routing rules too.
2. **If it is someone else's**, use the old host's own log. Open a made-up address on the live domain, such as
   `/check-` and a few random letters, then look for it in the site's access log in the host's control panel.
   If it is there, the domain is served from this host. If it is not, that proves nothing by itself, because
   a cache, a firewall or a slow log can hide it.
3. **Ask the owner** for a DNS export or a picture of the records. That settles it.
4. **Look for the new home, not for the absence of the old one.** Name the host that serves the site now, from
   its response headers, its control panel or its owner. A copy on the old host that looks the same as the
   live site proves nothing either way.

**If you still can't tell, the site is in use.** Keep it, say which question is open and who can answer it,
and leave it out of every delete request.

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
   it and how that was proven, what visitors see there today and where it will load from afterward, page and
   media counts compared, where its mail goes, and the backup's date against the site's last change. If a
   list or note disagrees with what you see, stop and settle it first.
3. Agree how long the old copy stays as a way back. Not the same day, unless the owner says so.
4. Get the yes for that site. The request names every domain; "the old sites" is not something anyone can
   check. Then cancel or delete.
5. Open every domain that was ever on the host, with and without `www`, over https: right after a delete, a
   plan change or a server move, and again two days later. A plan change can give sites a new address, and a
   domain whose DNS someone else holds keeps the old one.
6. Search every DNS zone for the old server's address. SPF records are the ones people forget.

To check a copy, use **review-site-copy**. To move the domain, use **cut-over-dns**. After each move, use
**capture-cutover-lessons** before you start the next.
