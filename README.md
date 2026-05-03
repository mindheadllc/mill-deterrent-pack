# Litigation Mill Deterrent Pack

> Drop-in clauses for your Terms of Service and Privacy Policy that make your company a harder target for serial-filing law firms — the ones that mass-produce demand letters under CIPA, ADA, BIPA, session-replay, pixel-tracking, and similar theories.

**This is not legal advice. Read [DISCLAIMER.md](DISCLAIMER.md) before doing anything.**

---

> ### 🚨 Already got a demand letter?
>
> Stop here. Go to **[`playbooks/just-got-served.md`](playbooks/just-got-served.md)** first. It's the entry point for defendants already in the middle of one of these. The "fortify your TOS" path on the rest of this page is for people who haven't been hit yet, or for *after* a current matter resolves. Do not modify your TOS while a demand is active.

---

## What this is

A set of contract clauses, integration playbooks, and explainers. You merge the clauses into your existing TOS and Privacy Policy. The goal is simple: make it cost more to file a junk claim against you than the firm expects to make from settling it.

Every clause in this pack is written as **anti-fraud screening** — a procedural step that any honest claimant can clear without trouble, and that a high-volume filing operation cannot clear at scale. That framing matters. Clauses that look like cost-punishment can be struck as unconscionable in consumer contracts. Clauses that look like fraud-prevention hold up better.

## Who this is for

You operate a consumer-facing online service — e-commerce, SaaS, content site, lead-gen — and:

- You already have an arbitration clause in your TOS, or you're about to add one.
- You've started getting form-letter demands. Or you've watched it happen to someone else and want to get ahead of it.

This pack is **not** for B2B contracts, employment agreements, or any contract where you and the other side have equal bargaining power.

## How the racket works

The economics of a serial-filer law firm (sometimes referred to as a "litigation mill") look like this:

1. **Pick a statute that pays statutory damages with low proof requirements.** Per-violation dollar amounts. No need to prove actual harm.
2. **Find a piece of technology common across many websites** — a tracking pixel, a chat widget, a session replay tool, a missing alt tag. Build the legal theory once.
3. **Source claimants in bulk** through paid plaintiff networks, repeat plaintiffs, or advocacy mailing lists.
4. **Mass-produce demand letters** from a template. Set the settlement number low enough that paying it is cheaper than fighting it — usually $5K to $25K.
5. **Settle most of them on first contact.** Drop the ones that push back. Move on to the next batch.

The whole thing only works because most defendants quietly settle. The math always favors quick settlement on a single case. But the firm files hundreds of cases. Your case is one row in their spreadsheet.

The model breaks the moment **it costs them more to bring the case than they expect to make from settling it.** Every clause in this pack is built to push that lever.

## What's in the pack

| Path | What's there |
|---|---|
| [`provisions/`](provisions/) | The eight clauses, one per file. Each has the rationale, drafting notes, and risk tier. |
| [`templates/`](templates/) | Ready-to-merge TOS Dispute Resolution section and Privacy Policy tracking section. |
| [`playbooks/`](playbooks/) | What to do when a demand actually shows up. Includes a [just-got-served entry point](playbooks/just-got-served.md), a [10-step response playbook](playbooks/responding-to-a-demand.md), and a [procedural-objection letter template](playbooks/procedural-objection-letter.md). |
| [`docs/threat-model.md`](docs/threat-model.md) | The economics, in detail. |
| [`docs/enforceability-risk.md`](docs/enforceability-risk.md) | Honest tier-by-tier read on which clauses hold up under unconscionability review. |
| [`docs/why-each-provision.md`](docs/why-each-provision.md) | Why each clause is in here and what it actually does. |
| [`AGENTS.md`](AGENTS.md) | Instructions for AI coding agents (Claude Code, Cursor, etc.) integrating this for you. |

## The three tiers

Not all clauses are equal under unconscionability review. The pack tiers them honestly:

- **Tier 1 — Solid.** Clauses that likely hold up across U.S. jurisdictions. Notice content rules, claim-substantiation rules, class-action waiver, choice of law and venue, naming the tracking technologies you actually use.
- **Tier 2 — Probably OK, depends on jurisdiction.** Pre-arbitration cooling-off period, mandatory principal-level meetings, fee-arrangement and prior-claims disclosure (framed as anti-fraud screening).
- **Tier 3 — Aggressive. May get cut.** Pre-merits good-faith review, claimant pays arbitration costs, full cost reimbursement on a bad-faith finding.

**A Tier 3 clause that gets struck still did its job** if the *threat* of it kept the filing from happening in the first place. Serial-filer firms don't pay outside counsel to litigate the unconscionability of your TOS for a $10K case. They move on and find a softer target.

## How to use this — for humans

1. Read [DISCLAIMER.md](DISCLAIMER.md). Twice.
2. Read [`docs/threat-model.md`](docs/threat-model.md) and confirm this pattern actually applies to you.
3. Read [`docs/enforceability-risk.md`](docs/enforceability-risk.md) to see which clauses are durable and which are aggressive.
4. Open your current TOS next to [`templates/tos-dispute-resolution.md`](templates/tos-dispute-resolution.md). Open your current Privacy Policy next to [`templates/privacy-policy-tracking.md`](templates/privacy-policy-tracking.md).
5. Merge selectively. Pick the tier you're comfortable with. You don't need all eight clauses to get most of the deterrent — the notice gate, the consent language, and the class waiver alone will turn most volume filers away.
6. **Have your lawyer review before you publish.** Jurisdictions differ. Statutes change. This pack is a starting point. It is not a finish line.

## How to use this — for AI agents

Point your coding agent at this repo and tell it:

```
Read AGENTS.md, then help me integrate the appropriate clauses
from this pack into my TOS and Privacy Policy. Ask me about
my jurisdiction, current arbitration provider, and risk tolerance
before changing anything.
```

The agent will pick up [AGENTS.md](AGENTS.md) and follow the integration protocol there.

## What this does NOT do

- **Doesn't stop a real claim.** This pack raises the cost of frivolous filings. It does nothing — and is not designed to do anything — about a customer with a real complaint.
- **Doesn't fix actual compliance problems.** If you have an undisclosed tracking pixel, fix the underlying disclosure. Don't paper over it with contract language.
- **Doesn't work everywhere.** Some states limit how aggressive consumer arbitration clauses can get. This is intended for the USA, if you're outside of the US, I have no idea if this works
- **Doesn't replace insurance.** Carry coverage appropriate to your business.

## License

[MIT](LICENSE). Use it. Attribution is appreciated but not required. No warranty.

## Contributing

Pull requests welcome. Especially:

- Notes on jurisdiction-specific quirks.
- Outcomes you've actually seen — what got enforced, what got struck.
- New filing patterns worth adding to the threat model.

This pack describes patterns, not parties. Keep it that way.
