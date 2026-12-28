# tracking-loss-audit

An agent skill that audits a website for conversion tracking an ad blocker
refuses — naming the exact filter rule behind each block and what measurement
it costs.

Built for [Claude Code](https://claude.com/claude-code) and other agents that
load [agent skills](https://code.claude.com/docs/en/skills), and laid out to
match the [marketingskills](https://github.com/coreyhaines31/marketingskills)
convention.

## Running it

```bash
node skills/tracking-loss-audit/scripts/audit.mjs https://example.com
node skills/tracking-loss-audit/scripts/audit.mjs https://example.com --json
```

No dependencies. Node 18+ and its builtins only. Network access is required:
filter lists are fetched live and cached for 12 hours.

## What it reports

```
BLOCKED REQUESTS: 16 of 161 observed

  [critical] Google Tag Manager (web container)
    https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX
    blocked by: ||googletagmanager.com^  (EasyPrivacy)
    you lose: Every tag the container fires. A block here takes out Google Ads,
              GA4 and any third-party pixel configured inside it, all at once.
```

And, when a site proxies its tags through its own domain:

```
SAME-ORIGIN PROXY, STILL BLOCKED

  Rule: ?v=2&tid=g-$1p  (EasyPrivacy)
    matches on "v=2"    -- GA4 Measurement Protocol version
    matches on "tid=G-" -- GA4 measurement ID parameter
    affects 17 collection path(s) on your own domain
```

That second case is the one worth having a tool for. Moving tags to a
first-party host is widely sold as a way around ad blockers, and for the
Measurement Protocol it is not: `v=2`, `tid=G-` and `/g/collect` are the wire
format, so a rule anchored to them matches whatever host and path the request
is served from.

## How it works

1. Fetches the page and extracts script tags, GTM container ids, GA4 and Google
   Ads ids, and URLs named in the source.
2. **Fetches each GTM container's own JavaScript.** Containers are served
   publicly to anyone holding the id and name every vendor endpoint they will
   call, so one request reveals the whole tag inventory — including tags that
   fire only on events a crawler would never trigger.
3. **Follows same-origin proxy loaders.** A proxied setup serves its loader from
   the site's own domain under an opaque path, so neither host nor path is
   matchable. The loader is where it stops being invisible: it has to name the
   collection paths it posts to.
4. Matches everything found against the four lists uBlock Origin enables by
   default — EasyList, EasyPrivacy, uBlock filters and Peter Lowe's.
5. Reports cookie lifetime and CNAME-cloaked tracking subdomains.

## What it will not tell you

**The percentage of traffic you are losing.** A page cannot tell you what share
of its visitors run a blocker; that is a property of the audience and varies by
an order of magnitude between a developer tool and a retail brand. Figures in
circulation are estimates presented as measurements, and repeating one is what
gets a report dismissed by the one reader who knows their own numbers.

What it reports instead is checkable in devtools in a minute: these requests,
these rules, this loss.

The real figure is only measurable from the document path — count the page loads
the server served, count the ones the tag reported, and the gap is the loss.
Anything downstream of script execution cannot see the page loads where the
script never ran, so it cannot know what it is missing.

## Accuracy

`scripts/matcher.mjs` is a restricted Adblock Plus matcher. It implements the
rule forms it can match exactly and **skips and counts** everything else,
reporting the share with every run — about 96.8% of rules on the current lists.
Findings are a floor, never a complete list. Under-reporting is the deliberate
direction: a missed block is a gap in a report, an invented one is a false claim
about someone's site.

`scripts/verify-matcher.mjs` compares it against
[`@ghostery/adblocker`](https://github.com/ghostery/adblocker), the engine
behind Ghostery, across 27 URLs covering each vendor, several same-origin proxy
shapes, and cases that must not be reported. Current status: **27/27 agreement,
zero false positives.** The engine is a development-time oracle, installed with
`--no-save`, and is not required to run the audit.

```bash
npm install --no-save @ghostery/adblocker
node skills/tracking-loss-audit/scripts/verify-matcher.mjs
```

Sources for every claim about filter rules and browser behaviour are in
[`references/why-blocking-happens.md`](skills/tracking-loss-audit/references/why-blocking-happens.md),
cited to WebKit's own posts and the published filter lists rather than to vendor
blogs — which, on this topic, are unreliable in a consistent direction.

## Licence

MIT. See [LICENSE](LICENSE).
