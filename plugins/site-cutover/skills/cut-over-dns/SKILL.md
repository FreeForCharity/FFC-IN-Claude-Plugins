---
name: cut-over-dns
description: Guides a DNS cutover from an old web host to a new one, step by step, covering record inventory, mail safety, nameserver changes, domain binding, certificates, checks and rollback. Use this whenever someone wants to point a domain at a new site, change nameservers, move DNS providers, "go live" with a new website, or when a site shows a 404, a certificate warning, a bare page or stopped mail right after a DNS change.
---

# Cut over DNS

Order matters more than speed. Nearly every bad cutover has one of three causes: something was not
ready before DNS moved, mail was forgotten, or nobody stayed to the end.

You prepare and check. **Changing live DNS needs the owner's yes, for this domain, today**, with the old
and new addresses both shown in the question. If you have no tool for a step, give the person the exact
values to enter and wait for them to confirm.

Providers change their screens and limits. Look up the current instructions for the exact registrar, DNS
provider and host before you give steps.

## 1. Before DNS moves

Stop if any of these is not true:

- [ ] The copy passed a full review (**review-site-copy**), and the owner has said yes to this copy.
- [ ] The new host is ready to answer for this domain: the custom domain is set, or you have checked
      exactly how and when it gets set. **A file or setting that is missing is the most repeated cause of
      an outage.** A tool that skips it with a warning will still move DNS.
- [ ] **No other site or account already holds this domain** at the new host. Many hosts let only one project
      use a name, and an old test page in someone's personal account is enough to block yours. Try the name
      there first, or ask the host.
- [ ] Every approval and every person needed for the **last** step is available now. A gap between "DNS
      moved" and "new host accepts the domain" is an outage.
- [ ] You know who controls the DNS zone and can change it back.
- [ ] You have a full copy of today's records, taken from the live nameservers.
- [ ] You know where mail goes, and those records are not part of this change. If there is no MX record, or
      it names the website's own domain, mail follows the website and stops when it moves. Move the mail
      first.
- [ ] **No other name follows the website by accident.** List every record that is an alias (CNAME) of the
      root domain or `www`, such as `mail`, `webmail` or `shop`. Each one moves with the site. Ask which
      server name people typed into their mail program, and give a used name its own record first.
- [ ] You know whether the old site sends a `Strict-Transport-Security` header. Browsers that have seen it
      don't let visitors past a certificate warning, so until the new certificate arrives they are locked
      out. Turn it off well ahead if you can, and pick a quiet hour.
- [ ] Domain ownership checks, forms, donation provider settings and analytics are ready for the final
      address.
- [ ] Time-to-live values were lowered at least a day before, if the provider allows it.

## 2. If the DNS provider also changes

Do it as **two moves on two days**. First move the nameservers, with every record still pointing at the old
host. Check mail and the website. Then move the website.

1. **Build the record list from more than one source.** An export, the control panel, common names, and
   public certificate logs. Old hosts often refuse to list a zone, and automatic imports miss records or
   come up empty while reporting success.
2. **Compare each name against both sets of nameservers** before you switch. Look hardest at MX, SPF, DKIM,
   DMARC and other TXT records. Long values get cut and quotes get lost on import.
3. A name has **one** SPF record. If you change it, remove the old one in the same step. Turning on a
   provider's mail forwarding often adds a second one; merge the two.
4. **Replace every nameserver** at the registrar, not only the ones you recognise. Turn off DNSSEC at the
   old provider first if it is on, and wait for that to clear.
5. **Read the nameservers back from the registry.** A tool that says "updated" may only have changed its
   own record.
6. Leave the old provider's records complete. They are your way back.
7. **Once the website has moved, correct its address at the old provider too**, or ask whoever holds that
   account to. Some systems, the new host's own check among them, can go on asking the old nameservers for a
   day or more, and there they still get the old host.

## 3. The cutover

1. Say what will change, what visitors may see, and who does each step. Certificate warnings for up to an
   hour can be normal.
2. Change the website records only: the root domain and `www`. Enter all addresses for one name together,
   and remove what is left of the old ones. A forgotten IPv6 (AAAA) record sends some visitors to the old
   host.
3. **Finish straight away:** make the new host accept the domain. Don't leave between the two.
4. Wait for the certificate, then turn on the setting that forces HTTPS. If it is slow, open the `https://`
   address yourself and use the host's own "check again" button before you remove and add the domain again.
   HTTPS can work while the settings page still shows a warning.
5. Do one domain fully before you start the next, or run a small batch in which every item was ready before
   the first change.

## 4. Prove it

Look at the live addresses. A green run or a "success" message is not proof.

- [ ] All four of these end at one address with a valid certificate: `http://` and `https://`, with and
      without `www`.
- [ ] The nameservers the registry lists give the new answer, and **only** the new host's addresses. One old
      address left beside them sends some visitors to the old site while every check on the new one passes.
- [ ] The home page **and** an inner page load with their pictures, styles and scripts.
- [ ] Old addresses redirect. Test a deep one, not only the home page.
- [ ] Mail records are unchanged. Ask the owner to send and receive one message.
- [ ] Donate, contact and sign-up reach the right place.
- [ ] Automatic checks ran **after** the final version was published. Earlier ones raise false alarms.

If something looks wrong, check in this order:

| What you see | Likely cause |
|---|---|
| The new host's own 404 page | It does not know the domain yet, or another account holds it. Bind it |
| A certificate warning | The certificate is still being issued, or covers only one of the two names |
| A bare page with no styles | The certificate is not ready, or the site was built for a sub-folder address |
| The new host says the DNS is wrong, but every public resolver is right | Its check may still be asking the old nameservers. Ask those directly, correct the address there, then have it check again |
| The old site | Cached DNS, or one nameserver or address record still points at the old host |
| Works for you, not for others | DNS is still spreading. Ask several public resolvers |
| Mail stopped | An MX, SPF or forwarding record did not move, or an MX points at the website |

## 5. Going back

Decide before you start what would make you go back, such as donations failing or mail stopping. Going back
undoes **everything** you changed: the DNS records, the new host's domain setting, and any file that sets
the domain. Keep the old site running until the owner has agreed that the new one is right, and delete
nothing on the day of the cutover.

**Clearing up a test address:** when you stop using a name such as `staging.example.org`, delete its DNS
record first, and only then remove the name at the host. In the other order, anyone with an account there
may be able to claim it. If the host can verify that you own the domain, set that up and leave it on.

When it is done, use **capture-cutover-lessons** before you start the next domain.
