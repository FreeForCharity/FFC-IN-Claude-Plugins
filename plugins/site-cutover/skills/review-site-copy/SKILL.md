---
name: review-site-copy
description: Reviews a copied, exported or rebuilt website against the original before it goes live, using one repeatable checklist for pages, layout, scripts, forms, donations, policies, search settings and leftovers. Use this whenever someone asks "is this copy ready?", "does the new site match the old one?", "check my staging or preview site", "review this website migration", or is about to point a domain at a new version of a site.
---

# Review a site copy

A copy that builds without errors is not a copy that works. Most faults on migrated sites are found by a
person scrolling the page after the reviewer said it was clean. This skill prevents that by using one list,
on the published address, until a whole round finds nothing.

## How to run a review

1. **Review the published preview, beside the live site, in a real browser.** A local build is not enough:
   a preview in a sub-folder and a site at its own domain break in different ways. If you can't open the
   preview in a browser, say so plainly and don't call the page reviewed.
2. **Use desktop width and phone width**, and scroll every page to the bottom so that late-loading images
   and sliders appear.
3. **List every script on the copy.** For each, say what it did on the live site, then keep it, replace it
   or remove it. A script whose server is gone fails silently, and a screenshot does not show it.
4. Work through [references/review-checklist.md](references/review-checklist.md) in full.
5. Fix, publish again, and **start a new round**. The copy is ready when one full round after the last
   published fix finds nothing.

## What to do with what you find

- **Broken on the copy only:** fix it.
- **Broken on both:** still tell the owner. Recover what you can and correct what time has overtaken.
- **Only the owner can answer** (a phone number that differs, an old name, who receives a form): write
  one question per item, with the page's address and what you need back.
- **The same fault on a second site:** fix the tool or template that made it, then check the other sites.
- **A kind of fault not on the list:** add it to your own copy of the list.

## Things to handle with care

- **Tax and legal claims.** Don't carry "tax-deductible", a charity status or a registration number over
  just because the old site said it. Check the official register, and ask the owner when it doesn't match.
- **Donation and payment forms.** Check as far as the payment step. Never enter a card or complete a
  payment to test.
- **Test entries in forms** reach real people. Ask the owner before you submit one, and say it is a test.
- **Hacked originals.** Search the whole output for spam words, including the site title, description and
  settings files, not only the pages.
- **Children's names and photos.** Ask before publishing them again.

## Report

Lead with ready or not ready. Then list what is left, who each item waits on, any page that nobody could
open, and both addresses side by side. **Publishing the copy and moving the domain are two separate
decisions**, so ask for them separately.
