# Enforceability Risk

This page tiers every provision in the pack by how durable it is under unconscionability review and arbitrator scrutiny. Read this before deciding which provisions to merge.

**Key principle:** Severance is not failure. A Tier 3 provision that ultimately gets struck during a litigated unconscionability challenge still served its purpose if the *threat* of it deterred filings before any case got that far. Most mills will not litigate the unconscionability of your TOS for a $10K case. They move on.

That said, drafting matters. Provisions framed as anti-fraud screening track better than provisions framed as cost-punishment. The templates in this pack use anti-fraud framing wherever possible.

## The three tiers at a glance

| Tier | Description | Provisions | Recommended for |
|---|---|---|---|
| **Tier 1** | High-confidence enforceability across U.S. jurisdictions | Notice-content requirements; claim-substantiation requirement; class-action waiver; choice of law and venue; tracking-technology consent in Privacy Policy | All users |
| **Tier 2** | Likely enforceable, but jurisdiction-sensitive and dependent on framing | Pre-arbitration informal-resolution period; mandatory principal-level meetings; fee-arrangement and prior-claims disclosure (framed as anti-fraud screening) | Most users; check jurisdiction |
| **Tier 3** | Aggressive; high deterrent value; meaningful severance risk | Pre-merits frivolousness review; claimant-pays-arbitration-fees; full cost reimbursement on bad-faith finding | Users with high exposure or repeat-target profile |

## Tier 1: high-confidence

### Notice-content requirements

Requiring a claimant to provide their full identity, specific dates of access, URLs, timestamps, IP addresses, device details, and proof of standing as a precondition to bringing a claim is well-supported as a reasonable contractual notice provision. Courts and arbitrators routinely enforce notice provisions of comparable specificity in commercial contracts.

The framing matters: this is not "we refuse to address your claim unless you jump through hoops." It is "we cannot meaningfully investigate or respond to a claim without basic claimant-specific information." The latter framing is uncontroversial.

**Risk note:** Do not draft notice requirements so onerous that a good-faith claimant could not realistically comply. A requirement for IP addresses and timestamps is fine; a requirement for "all forensic evidence supporting the claim" is overreach and will be cut.

### Claim-substantiation requirement (Privacy Policy)

A provision requiring a claimant who alleges privacy or data-handling violations to produce a complete, unedited copy of the data they allege was improperly handled, along with a detailed explanation, is enforceable as a reasonable evidentiary precondition.

**Risk note:** Frame this as fact-development rather than burden-shifting. The claimant ultimately bears their burden of proof anyway; this provision just front-loads it.

### Class-action waiver

After *AT&T Mobility LLC v. Concepcion* and *Epic Systems Corp. v. Lewis*, class-action waivers in consumer arbitration are broadly enforced under U.S. federal law. There are state-law exceptions and edge cases (notably PAGA-style representative claims in California), but as a general matter this is durable.

**Risk note:** Pair the class waiver with severability language that does NOT extend to the class waiver itself — i.e., if the class waiver is struck, the entire arbitration clause should be void as well. This is standard *Concepcion*-era drafting; it prevents a court from invalidating the waiver while keeping you stuck in arbitration with a class.

### Choice of law and venue

Selecting the governing law and the venue for arbitration is standard and enforceable. Picking a defendant-friendly jurisdiction (e.g., Delaware, Nevada, Texas) is unremarkable and routine.

**Risk note:** A grossly inconvenient venue for consumer claimants (e.g., requiring a Florida resident to arbitrate in Alaska) can be struck as unconscionable. Pick a venue that is reasonable on its face.

### Tracking-technology consent (Privacy Policy)

Disclosing — by name, where possible — the tracking technologies you use (Google Analytics, Meta Pixel, session replay tools, advertising pixels) and stating that continued use of the service constitutes consent is the standard structure for U.S. privacy disclosures and is broadly enforceable.

**Risk note:** This works only if the disclosure is *accurate and current.* If your Privacy Policy lists tracking technologies you don't actually use, or omits ones you do, the disclosure is undermined. Audit before publishing.

## Tier 2: likely enforceable, jurisdiction-sensitive

### Pre-arbitration informal resolution period

A 60-day informal resolution period before any arbitration filing is enforceable as a reasonable condition precedent in most U.S. jurisdictions. Some courts have enforced similar provisions strictly (dismissing arbitration filings made before the period elapsed) and some have looked through the requirement when the parties were obviously at impasse.

**Risk note:** Don't make the period so long that it acts as a statute-of-limitations trap. 60–90 days is the comfortable range. Six months or longer starts to look pretextual.

### Mandatory principal-level meetings

A requirement that the principals of both parties attend at least one or two pre-arbitration resolution meetings is unusual but defensible if framed as good-faith negotiation, not as a procedural hurdle.

**Risk note:** This is the provision most exposed to "burdensome on the consumer" critique. Mitigate by: (a) allowing video attendance, (b) allowing the consumer's authorized representative or counsel to attend in their place, (c) not requiring travel, (d) keeping the meeting count low (one or two, not five). The template uses two meetings with video allowed.

### Fee-arrangement and prior-claims disclosure (as anti-fraud screening)

This is the highest-leverage Tier 2 provision. Requiring a claimant to disclose their fee arrangement with counsel and any history of substantively similar prior claims is unusual but defensible *if framed as anti-fraud screening* — the same way a court would order disclosure of plaintiff history if a defendant alleged a barratry or champerty pattern.

The framing matters enormously here. As a fee-shifting provision, this is suspect. As a disclosure-driven anti-fraud screen tied to a clear anti-fraud purpose ("to enable the arbitrator to assess whether claims are being asserted in good faith"), it is significantly more durable.

**Risk note:** Do NOT pair this with "and if claimant has filed similar claims, the claim is dismissed." The disclosure stands alone; the use of the disclosure is for the arbitrator's discretion. Drafting that converts the disclosure into automatic adverse outcomes will be struck.

## Tier 3: aggressive, severance risk

### Pre-merits frivolousness review

A provision requiring the arbitrator to conduct a threshold review of whether the claim was brought in good faith — before the merits — is aggressive. AAA and JAMS consumer rules generally do not contemplate this kind of pre-merits screen, and an arbitrator may decline to apply it or treat it as advisory.

**Why include it anyway:** As a deterrent, it works even if it never gets enforced. A mill reading your TOS sees "pre-merits good-faith review" and downgrades you as a target. The mill is not going to gamble that an arbitrator will refuse to apply your TOS.

**Severance risk:** Moderate to high. If challenged, an arbitrator may decline to enforce the procedural mechanic while still allowing the underlying disclosure obligations (Tier 2) to stand.

### Claimant-pays-arbitration-fees

In a consumer contract, requiring the consumer to pay all arbitration fees up front is widely understood to be unconscionable. Various states have specific rules limiting how much a consumer can be required to pay in consumer arbitration; AAA's consumer rules cap the consumer's filing fee at a low amount regardless of contract language.

**Why include it anyway:** Two reasons. First, the deterrent value: a mill weighing your contract sees this clause and assumes the worst. Second, the severability strategy: even if claimant-pays gets struck, having attempted to impose it does not invalidate the rest of your arbitration clause if the severability language is correctly drafted.

**Severance risk:** High in California and several other consumer-protective jurisdictions. Drafting around this requires careful severability and a specific carve-out: "to the maximum extent permitted by law and applicable arbitration provider rules."

### Full cost reimbursement on bad-faith finding

A provision that the claimant reimburses the respondent's full costs and fees if the claim is found to have been brought in bad faith is the most aggressive provision in the pack.

**Why include it anyway:** Same logic as the others. The threat of full cost reimbursement, even if rarely enforced, materially shifts the mill's expected-value calculation. A mill is not going to litigate the enforceability of this clause to find out — they move on.

**Severance risk:** High. Mitigate with three drafting moves: (1) tie it to a specific bad-faith finding by the arbitrator, not automatic, (2) cap the recoverable amount at a reasonable multiple of fees rather than uncapped, (3) frame it as available "consistent with applicable law and arbitration provider rules" so it bends rather than breaks under hostile scrutiny.

## Severability — the load-bearing provision

The severability clause is what makes the tiered approach safe. Drafted correctly, severability allows the Tier 3 provisions to be struck without taking the Tier 1 and Tier 2 provisions down with them.

The template uses standard severability with one critical exception: the class-action waiver is *non-severable* from the arbitration clause. If the class waiver is struck, the entire arbitration agreement is void. This is the *Concepcion*-era pattern that prevents a court from converting your individual arbitration clause into a class arbitration agreement.

Standard severability for everything else: any unenforceable provision is struck and replaced with the closest enforceable equivalent, with the rest of the contract continuing in force.

## Jurisdiction-specific notes (non-exhaustive)

### California

California's consumer-protection regime aggressively scrutinizes consumer arbitration. *McGill v. Citibank* limits prospective waivers of public-injunctive relief. PAGA representative claims are partially carve-out from class-waiver enforcement. CCP §§ 1281.97-1281.99 impose strict timelines on the party drafting the arbitration clause for paying fees, with severe consequences (including waiver of arbitration) for late payment. Tier 3 provisions are most exposed in California.

If you have material California exposure, get California counsel before publishing.

### EU / UK / Australia

Consumer protection in these jurisdictions broadly invalidates pre-dispute consumer arbitration clauses. The pack's framing is U.S.-centric and is not a defense in these jurisdictions. If your customer base includes meaningful EU/UK/AU presence, you need a separate jurisdiction-specific approach for those customers.

### Massachusetts, New Jersey, Washington

Each has notable consumer-arbitration restrictions. Less aggressive than California, more aggressive than the U.S. average. Tier 3 provisions face elevated severance risk; Tier 1 and Tier 2 are generally durable.

## What this means in practice

For most U.S.-only consumer-facing services:

- **Tier 1 alone** is a meaningful improvement over a generic TOS. Defensible everywhere.
- **Tier 1 + Tier 2** is the recommended baseline. Strong deterrent, durable across most jurisdictions.
- **Tier 1 + Tier 2 + Tier 3** is for high-exposure operators who are either already a target or expect to become one. Maximum deterrent value with managed severance risk.

If you are not sure which tier fits, default to Tier 1 + Tier 2. Add Tier 3 if and when you receive your first volume-filer demand.
