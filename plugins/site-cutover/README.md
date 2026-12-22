# Site Cutover

A Claude plugin for any organization that is moving websites off an old host: a nonprofit with one
WordPress site, or a volunteer team with fifty. It works in Claude Desktop, claude.ai, and Claude
Code. It contains skills only: no scripts, no connectors, and nothing that changes your DNS by itself.

| Skill | Use it when you want to… |
|---|---|
| `plan-host-shutdown` | List what is really on a host, back it up, and decide the order of work before you cancel |
| `review-site-copy` | Check a copied or rebuilt website against the original before anyone switches to it |
| `cut-over-dns` | Move a domain to its new home, step by step, and prove that it works |
| `capture-cutover-lessons` | Turn what went wrong this time into a step that prevents it next time |

The skills don't assume a particular host, DNS provider, or code platform. Where a provider matters,
they tell Claude to look up that provider's current instructions.

## Install

```
/plugin install site-cutover --marketplace FreeForCharity/FFC-IN-Claude-Plugins
```

You don't need to name a skill. Describe what you want, for example
"We're cancelling our web host next month. What do we need to do first?" or
"Is this copy of our website ready to go live?"

## Where these rules come from

[Free For Charity](https://freeforcharity.org) moves charity websites off paid hosting. Each rule here
was learned on a real move, and many were learned twice. The detailed record, with FFC's own tools, is
kept in FFC's internal runbooks; this plugin holds the parts that apply to anyone.

## Keeping it current

Lessons are written down in FFC's own lessons ledger first. When one would help another organization, it
is added here in general words, and `version` in `.claude-plugin/plugin.json` goes up. Corrections are
welcome as issues or pull requests on this repository.
