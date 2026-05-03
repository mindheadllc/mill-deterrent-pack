# Provision 1: Notice Gate

**Tier:** 1 (high-confidence)

**Belongs in:** Terms of Service, Dispute Resolution section.

## Purpose

Require any claimant to provide claimant-specific factual detail as a condition precedent to bringing a dispute. Forces template-driven volume filers to do per-claimant work upstream of any settlement leverage.

## Required disclosures from claimant

The notice provision requires the claimant to include, at minimum:

- Full legal name and current address.
- Email address(es) used in connection with the service.
- Specific date(s) of access to the service that form the basis of the claim.
- Specific URL(s) accessed.
- Approximate timestamps of the access.
- Device type, operating system, and browser used.
- IP address(es) used to access the service, if known to claimant.
- A factual basis for the claimant's standing to bring the claim, including the relationship between the claimant and the service.
- A specific description of the conduct alleged and the harm alleged.
- The legal theory or theories on which the claim is based.

## Sample drafting

> Before initiating any formal dispute resolution process under this Agreement, Claimant shall send Company a detailed written notice of the dispute. The notice shall include all of the following: (a) Claimant's full legal name and current postal address; (b) all email addresses Claimant has used in connection with the Service; (c) the specific date or dates on which Claimant accessed the Service that form the basis of the claim; (d) the specific URL or URLs accessed; (e) the approximate timestamps of the access; (f) the device type, operating system, and browser used; (g) the IP address or addresses used to access the Service, if known to Claimant; (h) a factual basis for Claimant's standing to bring the claim; (i) a specific description of the conduct alleged and the harm alleged; and (j) the legal theory or theories on which the claim is based. A notice that omits any of the foregoing is procedurally deficient, and the dispute resolution timelines under this Agreement shall not commence until a compliant notice is received.

## Why this is Tier 1

Notice provisions of comparable specificity are routinely enforced in commercial contracts. The provision is framed as fact-development necessary for meaningful investigation, not as a barrier to claim assertion. A good-faith claimant has all of this information; a mill running a templated operation does not, at scale.

## Drafting risks to avoid

- **Do not require information a good-faith claimant could not realistically have.** Forensic-grade evidence of interception, internal Company logs, or analysis of tracking pixel behavior are not appropriate notice requirements. The claimant has access to their own usage data, not yours.
- **Do not draft the consequence of non-compliance as automatic dismissal.** Frame it as suspension of the dispute resolution timeline until the deficiency is cured. Automatic-dismissal drafting risks being struck as a forfeiture provision.
- **Tie the notice content to the legal theory.** If the claim is, e.g., a privacy claim, the notice should require facts relevant to the privacy theory. A notice provision that requires irrelevant disclosures looks pretextual.

## Operational notes

When a notice arrives, audit it against this checklist:

1. Is each required element present?
2. Is each required element specific enough to be actionable (a name and address, not "John Smith, somewhere in Texas")?
3. Does the notice include a coherent legal theory, or is it a bare assertion of statutory damages?

A notice missing any element triggers a procedural objection requesting cure before any further obligation arises. See [`playbooks/procedural-objection-letter.md`](../playbooks/procedural-objection-letter.md).

## Cross-references

- Pairs with provision 3 (anti-fraud disclosure) — together they constitute the procedural threshold.
- Reinforced by provision 7 (tracking-technology consent in Privacy Policy) — accurate consent disclosures combined with claimant-specific access detail make consent factually verifiable.
