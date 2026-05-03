# Why Each Provision

A short rationale for each of the eight provisions in the pack — what it does, why it works, and the specific operational stage of the mill model it disrupts.

For drafting language, see [`templates/`](../templates/) and the per-provision files in [`provisions/`](../provisions/).

---

## 1. Notice gate (Tier 1)

**What it does:** Requires any claimant to provide claimant-specific factual detail — full identity, dates and times of service access, URLs visited, IP addresses, device information, proof of standing — before any obligation to address the claim arises.

**Why it works:** Mass-produced demands are templates. They cannot include claimant-specific timestamps, IPs, or device data without an investigation that destroys the volume model. A good-faith claimant has this information and can produce it; a mill running a templated operation cannot, at scale.

**Stage disrupted:** Demand generation. Forces actual per-claimant work upstream of any settlement leverage.

**Drafting note:** Frame as fact-development, not gate-keeping. The claimant ultimately bears the burden of proof on these facts anyway; the provision just front-loads it.

---

## 2. Pre-arbitration informal resolution (Tier 2)

**What it does:** Requires a 60-day informal resolution period before any arbitration filing, and at least two principal-level resolution meetings within that period.

**Why it works:** Mills do not put principals on the phone for templated cases. The unit economics don't allow it. Forcing principal attendance burns the firm's most expensive labor on cases that were structured to be paper-shuffles.

**Stage disrupted:** Demand generation and settlement extraction. Adds a floor of mandatory engagement that mills are not staffed for.

**Drafting note:** Allow video attendance. Allow authorized representatives. Cap the meeting count at two. These accommodations preserve enforceability while preserving the deterrent.

---

## 3. Disclosure requirements as anti-fraud screening (Tier 2)

**What it does:** Requires a claimant to disclose, as part of the initial notice, their fee arrangement with counsel and any history of substantively similar prior claims.

**Why it works:** This is the single most disruptive provision in the pack relative to the volume-filer business model. A serial plaintiff who has filed twelve substantively identical claims in the prior two years is a different proposition than a one-time consumer with a real grievance. Forcing that disclosure into the record changes how arbitrators read the case.

The fee-arrangement disclosure is similar. A plaintiff in a mill operation typically has a fee arrangement — contingency, fee-sharing, or referral — that an arbitrator reading it will recognize as part of an industrial filing pattern, not an individual dispute.

**Stage disrupted:** Plaintiff sourcing and demand generation. The mill cannot mass-produce a demand that includes truthful answers to these disclosures without exposing the operating pattern. The mill cannot mass-produce a demand that *omits* these disclosures because the omission is itself a procedural defect.

**Drafting note:** This provision must be framed as anti-fraud screening, not as fee-shifting or punishment. The disclosure stands alone; what the arbitrator does with it is in the arbitrator's discretion. Drafting that converts the disclosure into automatic adverse outcomes will be struck as unconscionable.

---

## 4. Pre-merits frivolousness review (Tier 3)

**What it does:** Authorizes the arbitrator to conduct a threshold good-faith review — using the disclosures from provision 3 — before reaching the merits, and to dismiss claims found to have been brought in bad faith.

**Why it works as deterrent (even if rarely enforced):** A mill weighing your contract against ten softer targets sees this provision and downgrades your priority. The provision does not have to be enforced to deter; it has to be visible.

**Stage disrupted:** Pre-filing target selection. Mills doing diligence skip targets that signal hardness.

**Drafting note:** This is the most aggressive provision in the pack. Tie it tightly to the disclosures in provision 3 so the rationale is "we cannot fairly screen for fraud without these disclosures, and the disclosures are most useful at the threshold." Frame as fraud prevention, not fee discipline.

---

## 5. Forum and cost (Tier 1 / Tier 3 mixed)

**What it does:** Selects the arbitration provider (typically AAA), the venue, and — in the Tier 3 form — allocates arbitration costs to the claimant.

**Why the forum choice matters:** Different arbitration providers have different rules and different administrative styles. AAA's consumer rules are well-known, broadly enforced, and predictable. Some mills file in providers whose rules they have learned to game; locking in your preferred provider eliminates that variable.

**Why the cost allocation matters (in Tier 3):** Mills rely on the claimant paying minimal arbitration fees. Shifting costs to the claimant — to the maximum extent permitted by applicable rules and law — flips the cost-asymmetry. Note that AAA's consumer rules cap consumer filing fees regardless of contract language; the contract provision still has deterrent value because most mills are not going to litigate the cap.

**Stage disrupted:** Settlement extraction. Removes the cost-asymmetry that the soft-settlement strategy depends on.

**Drafting note:** Always include a "to the maximum extent permitted by applicable law and arbitration provider rules" caveat. This makes the provision bend rather than break under hostile scrutiny.

---

## 6. Class-action waiver (Tier 1)

**What it does:** Restricts claims to individual capacity. No class actions, no representative actions (subject to PAGA-style state-law exceptions), no consolidated proceedings without consent.

**Why it works:** Mills sometimes try to leverage class theories for higher settlement value. A class waiver removes that leverage and forces every claim to stand on its individual merits.

**Stage disrupted:** Settlement extraction. Class threats are a major source of settlement leverage; eliminating the class option removes a major axis of pressure.

**Drafting note:** Class waivers are durable post-*Concepcion* but must be paired with non-severable drafting — if the class waiver is struck, the entire arbitration clause is void. This prevents a court from leaving you in arbitration *with* a class.

---

## 7. Tracking-technology consent (Tier 1, Privacy Policy)

**What it does:** Discloses by name the tracking technologies used (Google Analytics, Meta Pixel, advertising pixels, session replay tools) and states that continued use of the service constitutes consent.

**Why it works:** Tracking-pixel and session-replay claims depend on a "no consent" element. Naming the specific tracking technologies in your Privacy Policy and tying continued use to consent creates a clean factual record that the consent element fails. Mills shopping for an easy claim move on when the consent record is unambiguous.

**Stage disrupted:** Theory selection. Mills cannot file the standard pixel-tracking theory against a defendant whose Privacy Policy specifically names the pixel and ties consent to use.

**Drafting note:** Audit your actual tracking before publishing the disclosure. Naming pixels you don't use, or omitting pixels you do, undermines the consent record. The disclosure must be accurate and current.

---

## 8. Choice of law and venue (Tier 1)

**What it does:** Selects the governing law and the forum for any disputes that escape the arbitration clause (e.g., for injunctive relief or IP claims that you carve out).

**Why it works:** A claimant's-home-jurisdiction default favors plaintiffs. A defendant-friendly choice of law (Delaware, Nevada, Texas, or your state of operation) and a defendant-friendly venue removes that home-jurisdiction advantage and makes any escape-the-arbitration strategy more expensive to pursue.

**Stage disrupted:** All stages, marginally. Choice of law is not a single load-bearing provision but a baseline contributor to the overall hardness of the target.

**Drafting note:** Pick a venue that is reasonable on its face. A grossly inconvenient venue (requiring a Florida resident to litigate in Alaska) is the most common ground for venue clauses to be struck.

---

## How the provisions reinforce each other

The pack works as a stack, not as individual provisions:

1. The notice gate (1) requires claimant-specific information that mills cannot mass-produce.
2. The disclosures (3) require pattern-revealing information that mills cannot truthfully provide without exposing the operation.
3. The pre-arbitration meetings (2) require principal engagement that mills cannot afford at scale.
4. The pre-merits review (4) puts those disclosures to use.
5. The forum and cost provisions (5) and class waiver (6) remove settlement leverage.
6. The tracking consent (7) eliminates a common merits theory.
7. The choice of law (8) raises the cost of escaping the arbitration clause.

A mill scanning your TOS sees all of this together and concludes — correctly — that your case is not in their target distribution. They move on. The deterrent value is in the *combination*, not in any one provision standing alone.
