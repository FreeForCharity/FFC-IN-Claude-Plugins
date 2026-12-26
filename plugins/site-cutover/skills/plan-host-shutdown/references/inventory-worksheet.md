# Inventory worksheet

One row per domain, for the whole host, before any site is copied. Write "unknown" rather than leaving a
cell empty: an unknown is a task, an empty cell is forgotten.

| Column | Where to get it |
|---|---|
| Domain | The host's control panel **and** the owner's own list. They usually differ |
| Owner and best contact | Ask. Check that the address is still read |
| Registrar and expiry date | A WHOIS or RDAP lookup |
| Who can sign in to the registrar | Ask. If nobody can, start recovery now; it can take weeks |
| Nameservers today | The registry's answer, all of them. There may be more than two |
| Who controls that DNS account | Ask |
| Mail provider (MX) | DNS lookup, then check that the mail server's name still resolves |
| Mailboxes and forwarding in use | Ask the owner. This does not show in DNS |
| Subdomains | DNS export, control panel, and public certificate logs |
| What serves the site, and how that was proven | Look at the live pages and response headers. If a proxy hides the host, follow the steps in the skill. Can't tell means it is in use |
| Works today? | Open it. Note failing pages and since when |
| Features that need a server | Forms, search, shop, members, calendar, scheduled jobs |
| How it takes donations or payments | Provider, form address, and whether the form is in test mode |
| Traffic last month | The host's statistics |
| Backup: date of contents, checked how | Filled in after step 3 |
| Plan | Move, redirect, mail only, or retire |
| Decision by, and date | A name and a day |

## Questions for the owner, asked once and early

1. Is anyone else already working on a new website for you?
2. Which email addresses at this domain do you use, and where does each one arrive?
3. Who can sign in to the account where the domain name was bought?
4. What on the current site is out of date or wrong?
5. Do people give, pay, sign up or register through the site? Where do those answers arrive today?
