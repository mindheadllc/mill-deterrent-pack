# Provision 6: Class-Action Waiver

**Tier:** 1 (high-confidence under U.S. federal law post-*Concepcion*; jurisdiction-sensitive in California PAGA contexts)

**Belongs in:** Terms of Service, Dispute Resolution section.

## Purpose

Restrict claims to individual capacity. No class actions, no representative actions, no consolidated proceedings without consent. Removes a major axis of settlement leverage that mills sometimes use to inflate single-claimant cases into class threats.

## Structure

- All claims under this Agreement may be brought only in the parties' individual capacity.
- No class, collective, consolidated, or representative actions are permitted under this Agreement.
- The class waiver is non-severable from the arbitration agreement: if the class waiver is held unenforceable, the entire arbitration agreement is null and void with respect to the claim in question, and the claim shall proceed in court.

## Sample drafting

> Each party may bring claims against the other only in such party's individual capacity, and not as a plaintiff or class member in any purported class, collective, consolidated, or representative action. The arbitrator may not consolidate more than one party's claims and may not preside over any form of representative or class proceeding. If any portion of this class-action waiver is found to be unenforceable as to a particular claim, that claim shall proceed in a court of competent jurisdiction (subject to all other terms of this Agreement, including without limitation choice of law and venue under Section [X.X]), and the arbitration agreement shall be null and void as to that claim. The class-action waiver in this Section is non-severable from the arbitration agreement under Section [X.X]; severance of the class waiver from the arbitration agreement is not permitted.

## Why this is Tier 1

After *AT&T Mobility LLC v. Concepcion*, 563 U.S. 333 (2011), and *Epic Systems Corp. v. Lewis*, 138 S. Ct. 1612 (2018), class-action waivers in consumer and employment arbitration are broadly enforced under the Federal Arbitration Act. State-law attempts to invalidate class waivers are preempted in most contexts. The provision is the most durable structural element of modern consumer arbitration drafting.

## The non-severability point — read carefully

The class-action waiver must be drafted as **non-severable from the arbitration agreement.** If a court finds the class waiver unenforceable, the entire arbitration agreement should be void as to the claim in question, and the claim should proceed in court — not in a class arbitration.

This is the *Concepcion*-era pattern. Without it, a court that strikes the class waiver may leave you stuck in arbitration *with* a class — which is significantly worse for a defendant than litigating an individual claim in court.

The non-severability is one-way: the class waiver is non-severable from the arbitration agreement, but the rest of the dispute resolution provisions (notice gate, pre-arbitration meetings, disclosure requirements, pre-merits review, forum selection) remain severable from each other in normal severability fashion.

## Drafting risks to avoid

- **Do not omit the non-severability language.** Without it, a successful class-waiver challenge can result in class arbitration. Class arbitration is more expensive than individual court litigation in most cases.
- **Do not extend the class waiver to claims that cannot lawfully be waived.** Some state-law representative claims (most prominently California PAGA actions, though the doctrinal landscape there has shifted post-*Viking River*) may not be subject to pre-dispute waiver. Acknowledge these carve-outs explicitly to avoid having the entire waiver struck.
- **Do not draft the waiver to apply to non-signatories.** A class waiver only binds parties to the contract. Customers who never accepted the TOS — or whose acceptance UX is broken — are not bound by anything in the contract, including the class waiver. This is a TOS-acceptance-UX problem, not a drafting problem; it must be addressed at the acceptance layer.

## California-specific notes

California PAGA representative claims are partially exempt from class-waiver enforcement under California law, though the federal-preemption analysis post-*Viking River Cruises v. Moriana*, 596 U.S. 639 (2022), has narrowed the exemption. Drafters with material California exposure should consult California counsel on whether to include an explicit PAGA-specific carve-out.

A common drafting pattern: "Notwithstanding the foregoing, this class-action waiver does not apply to representative actions brought under California Labor Code § 2698 et seq. (the Private Attorneys General Act) to the extent such waivers are unenforceable as a matter of law; any such PAGA representative action shall be brought in a court of competent jurisdiction in accordance with Section [X.X]."

## Why this matters against the pattern

Mills sometimes file an individual demand with veiled or explicit references to a class theory — "this is one of many similarly situated consumers; consider the class implications." The class threat is a settlement multiplier. A clean, non-severable class waiver removes the multiplier. The claim proceeds individually or not at all.

For volume-filer operations, the absence of class leverage materially reduces the per-case settlement value. Combined with the procedural friction provisions (1-4) that raise the per-case cost, the class waiver is a structural piece of why this stack works.

## Cross-references

- Pairs with provision 5 (forum selection) — forum and class waiver are the structural arbitration architecture.
- Pairs with provision 8 (choice of law and venue) — choice of law affects how state-law class-waiver carve-outs are construed.
