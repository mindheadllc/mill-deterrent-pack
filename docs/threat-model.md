# Threat Model

## What this pack defends against

A specific business: high-volume, low-margin, contingency-fee law firms that file the same legal theory against many defendants and settle most of them quickly for cash. The pattern is statute-agnostic. The same operation runs CIPA wiretap claims, ADA web-accessibility claims, BIPA biometric claims, session-replay theories, pixel-tracking claims, and whatever statute comes next that fits the model.

This pack is **not** for defending against a single customer with a real grievance. That's a different problem. Solve it with customer service.

## How the money works

A serial-filer firm has roughly this P&L per case:

| Cost | Per case |
|---|---|
| Sourcing the plaintiff | $50–$500 |
| Generating the demand letter (templated) | $100–$300 |
| Initial filing fee | $0–$400 |
| Legal labor through settlement | $500–$2,500 |
| **Total to bring the case** | **$650–$3,700** |

Settlement targets:

| Settlement type | Range |
|---|---|
| Fast / soft settlement | $3,000–$8,000 |
| Standard settlement | $8,000–$25,000 |
| Hard-fought settlement | $25,000–$75,000+ |

The model works because most defendants settle softly. The few who fight back get dropped. Across hundreds of cases a year, the soft settlements cover the dropped cases plus the lost effort, and the standard settlements provide the margin.

**The model breaks under any of these conditions:**

1. The cost to bring a case exceeds the soft-settlement target.
2. The defendant's cost to defend is below the soft-settlement target — because no defendant settles for more than it would cost them to fight.
3. The probability of any settlement at all drops materially.
4. The defendant has signaled — clearly, before any demand arrives — that they will not settle softly.

This pack is calibrated to do all four.

## The five stages of a serial-filer case, and where this pack interrupts each

### Stage 1 — Pick the legal theory

The firm picks a statute that pays statutory damages with low proof requirements, a technical artifact common across many websites, a friendly forum, and case law that hasn't yet ruled the theory out.

**Where the pack interrupts:** A little. You can't talk a legal theory out of existence. But you can disclose the technology you use specifically and tie consent to use, which makes the "no consent" element harder to plead.

### Stage 2 — Find the plaintiff

The firm sources claimants through paid plaintiff networks, repeat plaintiffs (some plaintiffs file dozens of nearly-identical claims a year), advocacy lists, or scraped data.

**Where the pack interrupts:** A lot. The disclosure clauses force a serial plaintiff to put their plaintiff history on the record before the merits even come up. A plaintiff who has filed twelve substantively identical claims in the last 24 months looks different from a one-time consumer with a real complaint. Arbitrators read the record.

### Stage 3 — Generate the demand

The firm uses a template. The demand varies the defendant name, the alleged technical artifact, and the dollar amount. It's engineered to look heavy enough to pressure a quick settlement without requiring any real per-claimant investigation.

**Where the pack interrupts:** This is where the pack does the most work.

The notice gate forces every demand to include claimant-specific facts: full identity, dates of access, URLs, timestamps, IP addresses, device info, and standing. A template demand can't include these. Including them requires actual per-claimant investigation, which destroys the volume model.

The two-meeting requirement forces the firm's principals onto a video call. Serial-filer firms don't put senior people on a $10K case. They use associates and paralegals — that's what makes the model profitable. A two-meeting principal requirement burns the firm's most expensive labor on a case that was structured to be a paper-shuffle.

### Stage 4 — Squeeze the settlement

The firm relies on the math: defense costs more than settlement, so most defendants settle. That's the whole game.

**Where the pack interrupts:** The class-action waiver removes the "this is one of many" leverage. The venue and choice of law remove the home-jurisdiction advantage. The Privacy Policy's claim-substantiation requirement puts the burden of producing evidence back on the claimant before the merits get discussed. The bad-faith screen (Tier 3) creates the prospect — even if remote — that the claimant ends up paying both sides' costs. That alone shifts the firm's math.

### Stage 5 — Drop or settle

When a defendant pushes back hard, the firm triages. They have many cases. Investing real time in any one defendant is irrational unless the case is unusually valuable. They drop quietly, refile against an easier target, and move on.

**Where the pack interrupts:** Indirectly, but powerfully. The visible presence of these clauses in your TOS — *before any demand even arrives* — is a signal to firms doing pre-filing diligence. They scan your TOS, see the gates, and skip you. The pack's biggest deterrent value is at the *pre-filing* stage, not the response stage.

## Patterns this pack covers

The pack is statute-agnostic. The same clauses defend against (not exhaustive):

- **Wiretap and electronic interception claims.** Pixel tracking, session replay, "real-time interception" framings of routine analytics.
- **Web-accessibility claims.** Statutory damages for missing alt text, keyboard-navigation gaps, inaccessible images. Volume filings against e-commerce sites.
- **Biometric data claims.** Face geometry, voice prints, fingerprints stored in mobile apps. Statutory damages per individual.
- **Cookie and tracking-disclosure claims.** Failure-to-disclose theories. Mismatched-consent-banner theories.
- **Data-broker and personal-information sale claims.** Mass filings under emerging state privacy regimes.
- **Robocall, SMS, and TCPA claims.** Templated filings against companies running automated marketing.

The same shape repeats: statute with statutory damages, common technical artifact, sourced plaintiff, templated demand, settlement target below defense cost. The pack defends the *shape*, not any one statute.

## Patterns this pack does NOT cover

- **A single customer with a real complaint.** Different problem. Solve it through customer service, not contract drafting.
- **Government enforcement actions.** Regulators are not bound by your arbitration clause. Compliance is the only defense.
- **Class actions filed in court despite an arbitration clause.** If a court finds your clause unenforceable, you're in court regardless of what your TOS says. The pack improves the odds your clause is enforced. It can't guarantee it.
- **Trade secret theft, IP claims, or unfair competition by a competitor.** Different threat model. Carve these *out* of your arbitration clause; don't subject them to it.
- **Employment claims.** Employment arbitration is a separate body of law with separate rules. Don't use this pack for employee-facing terms.

## When to stop and reconsider whether this pack applies to you

Stop and reconsider if any of these are true:

- You have an actual undisclosed compliance gap. Fix the gap. Don't paper over it.
- Your customer base is mostly EU, UK, or Australia. Consumer law there limits or invalidates several of these clauses. Get local counsel.
- You're a regulated entity (healthcare, finance, children's services). Sector-specific law overrides general consumer-arbitration drafting.
- Your TOS-acceptance UX is broken. No clickwrap, no prominent disclosure, no record of acceptance. The clauses don't bind users who never accepted them.
- You're facing an active claim right now. **Do not modify your TOS mid-claim** without counsel — it can be characterized as evidence of consciousness of liability.

## The core insight

This pack does not "stop" frivolous claims. It changes the economics of bringing them. A serial-filer firm weighing your TOS against ten other potential targets will reliably pick a softer one. The fact that you have to fortify your TOS at all is the cost of running a consumer-facing online service in this filing environment. But that cost, paid once, recurs forever as deterrence.
