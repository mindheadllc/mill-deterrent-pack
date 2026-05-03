# Playbook: Responding to a Demand

> **Read [DISCLAIMER.md](../DISCLAIMER.md) before using this playbook. Have counsel involved in any actual response.**

When a demand letter arrives — typically a "Notice of Dispute," "Demand for Arbitration," or similar — work this playbook in order. Do not skip steps. Do not improvise.

## Step 0 — Don't panic, don't pay, don't ignore

Before doing anything else:

- **Do not pay any settlement amount on first read.** Mills set settlement targets at a level designed to look attractive against the cost of defense; the math always favors quick settlement on a single-case basis. The math you should be running is the *portfolio* math: if you settle this one, the same firm or a similar firm will be back. Soft-target reputation compounds.
- **Do not ignore the demand.** Failure to respond can be characterized as default. Even if the demand is procedurally deficient (it usually is), respond — with a procedural objection, not silence.
- **Do not call opposing counsel and start negotiating.** Anything you say can be used. Get the letter into a workflow before any contact.

## Step 1 — Triage

Within 24 hours of receipt:

1. **Log the demand.** Date received, method (email, postal mail, certified mail, arbitration provider portal), counsel of record, claimant of record, statute or theory invoked, amount demanded, deadline if any.
2. **Identify the response deadline.** Many demands include a soft deadline ("respond within 14 days"). Most are not contractually binding deadlines but should be acknowledged in your response.
3. **Engage counsel.** Even if you intend to handle the response in-house, have counsel review the demand and the proposed response. If you do not have a counsel relationship for this category of work, establish one now.
4. **Pull your TOS and Privacy Policy** as in effect on the alleged date(s) of access. If you have made changes since, you may need to invoke the version that was operative against the claimant.

## Step 2 — Audit the demand against your notice requirements

Using your TOS notice provisions (per [`provisions/01-notice-gate.md`](../provisions/01-notice-gate.md)) and disclosure requirements (per [`provisions/03-disclosure-requirements.md`](../provisions/03-disclosure-requirements.md)), audit the demand for procedural deficiencies. For each required element, mark present / absent / partial:

- [ ] Claimant's full legal name
- [ ] Current postal address
- [ ] Email addresses used in connection with the Service
- [ ] Specific date(s) of access
- [ ] Specific URLs accessed
- [ ] Approximate timestamps
- [ ] Device type, OS, browser
- [ ] IP address(es) used
- [ ] Factual basis for standing
- [ ] Specific description of the conduct alleged
- [ ] Specific description of the harm alleged
- [ ] Legal theory or theories
- [ ] Fee arrangement disclosure
- [ ] Prior similar claims disclosure

A demand missing any element is procedurally deficient. Most templated demands are missing several.

## Step 3 — Verify the underlying facts

Before drafting any response, verify what your records actually show:

- **Did the claimant access the Service on the alleged dates?** Check your access logs, server logs, and any analytics tools. If your records show no access on the alleged dates, that is a substantive defense; surface it carefully (you do not want to commit to a representation that is wrong because of log retention gaps).
- **Did the claimant accept the TOS?** Check your acceptance records. If clickwrap, you should have a record of consent. If browsewrap, the binding force is weaker.
- **Was the alleged tracking technology actually in use on the alleged dates?** Check your tag-management configuration history and your Privacy Policy as in effect on those dates. A claim alleging use of a tool you weren't using is substantively defective.
- **Was the Privacy Policy disclosure of the alleged tool in place?** The version of the Privacy Policy operative on the date of alleged access controls — not the current version.

Document each finding in writing in a privileged memo. Do not communicate findings to opposing counsel until your response is structured.

## Step 4 — Search for the pattern

Mills file the same theory against many defendants. Spend 30–60 minutes searching:

- Public arbitration records (AAA case management portal where available, JAMS portal where available).
- PACER for federal court filings under the same theory.
- State court dockets in claimant counsel's home jurisdiction.
- News and trade press for write-ups of similar claims.
- Online forums (Reddit, founder communities) where defendants discuss similar demands.

If you find a pattern — same counsel, similar theory, multiple defendants in the prior 24 months — that is direct evidence supporting a Section [X.5] threshold-review motion if the matter advances to arbitration. Document it now.

## Step 5 — Draft the procedural objection response

Use the template at [`playbooks/procedural-objection-letter.md`](procedural-objection-letter.md) as a starting point. Tailor it to:

- The specific procedural deficiencies you identified in Step 2.
- The specific facts you verified in Step 3.
- The pattern evidence you collected in Step 4 (referenced but not necessarily attached).

The response should:

- Acknowledge receipt of the demand.
- Identify the procedural deficiencies.
- State that the dispute resolution timeline does not commence until a compliant notice is received.
- Decline to engage on the merits at this stage (premature).
- Reserve all rights.
- Specify a method and address for delivery of a compliant notice.

The response should NOT:

- Engage on the merits of the underlying theory.
- Concede facts beyond what you have verified.
- Make any settlement offer.
- Threaten counterclaims or sanctions (premature; preserve those for later).
- Be antagonistic in tone. The arbitrator, if one is ever involved, will read every letter you sent.

## Step 6 — Send and track

- Send the response via the same method as the demand was received, plus one additional verifiable method (email plus certified mail is standard).
- Log the date sent and the deliverable confirmations.
- Diary the next likely deadline (usually 14–30 days for the claimant to provide a compliant notice).

## Step 7 — Decide on disclosure and pattern documentation

Do not publicly discuss the demand or the response. Mills sometimes file additional claims against defendants who go public and use it as an aggravating factor in subsequent proceedings.

Internally, document the matter for institutional memory:

- Demand letter, response letter, and all subsequent correspondence in a single matter folder.
- Privileged memo summarizing findings from Steps 3 and 4.
- Diary entries with deadlines.

If you receive a second demand from the same counsel or under the same theory in the next 12 months, the matter folder is the foundation for your response.

## Step 8 — If the claimant cures the deficiencies

If the claimant responds with a compliant notice that addresses all the deficiencies you identified:

- The dispute resolution timeline now commences.
- Begin the informal resolution process under Section [X.3] of your TOS — schedule the principal-level meetings.
- Continue to verify the underlying facts based on the now-specific information.
- At this point, evaluate substantive merits: do the now-specified facts actually constitute a violation of your Privacy Policy or applicable law?

If the claim has substantive merit at this stage, the playbook stops here and you transition to a different decision tree (settlement, defense on merits, regulatory disclosure if applicable). The provisions in this pack defend against frivolous filings; they are not a tool against meritorious complaints.

## Step 9 — If the claimant abandons the matter

A high percentage of templated demands are abandoned after a procedural objection response. The mill triages and moves on.

If the claimant does not cure the deficiencies within a reasonable period:

- Note the abandonment in your matter file.
- Do not chase. Silence is the desired outcome.
- Diary a 12-month follow-up; if a similar demand arrives in that window from the same counsel, the prior abandonment is part of the record.

## Step 10 — If the claimant proceeds to arbitration despite the deficiencies

If the claimant files with the arbitration provider despite the deficient notice:

- File a procedural objection with the arbitration provider citing the contractual notice requirements and the unmet conditions precedent.
- Do not pay administrative fees until the procedural objections are resolved.
- Ready the Section [X.5] threshold-review motion (per [`provisions/04-bad-faith-screen.md`](../provisions/04-bad-faith-screen.md)) for filing once an arbitrator is appointed.
- Engage counsel for the arbitration. This is not the stage for in-house response.

The matter file you have built through Steps 1–7 is the foundation for the procedural objection and the threshold-review motion. The investment in the matter file pays off here.

## Common mistakes to avoid

- **Settling on first contact without auditing the demand.** Soft settlement compounds reputation as a soft target.
- **Engaging on the merits when the demand is procedurally deficient.** Surfaces facts the claimant did not have.
- **Antagonistic tone in correspondence.** The arbitrator reads everything.
- **Missing the response deadline.** Even if not contractually binding, a missed deadline weakens your procedural position.
- **Going public.** Increases retaliation risk.
- **Modifying the TOS mid-claim.** Can be characterized as evidence of consciousness of liability. The version of the TOS operative on the date of alleged access controls.
- **Failing to engage counsel on a real arbitration.** In-house response is appropriate for the procedural-objection stage. Once an arbitrator is involved, get counsel.
