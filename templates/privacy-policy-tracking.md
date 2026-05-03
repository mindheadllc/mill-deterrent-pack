# Drop-In Template: Privacy Policy — Tracking Technologies and Disputes

> **Read [DISCLAIMER.md](../DISCLAIMER.md) before using this template.**
>
> This template provides Privacy Policy language to coordinate with the Terms of Service template at [`templates/tos-dispute-resolution.md`](tos-dispute-resolution.md). It is not a complete Privacy Policy. Merge it into your existing Privacy Policy alongside your existing data-collection, data-use, data-sharing, retention, and user-rights sections.
>
> Bracketed `[fields]` indicate places where you must fill in specifics.

---

## Section [X]. Tracking Technologies and Consent

The Service uses tracking technologies provided by third parties to enable analytics, advertising, attribution, and related functionality. The technologies in current use include, without limitation, the following categories:

- **Analytics:** [Google Analytics, and any other analytics tools you use — name them].
- **Advertising and attribution:** [Meta (Facebook) Pixel, and any other advertising or attribution pixels — name them].
- **Session recording / replay:** [name any session replay tool you use, or omit this bullet if none].
- **Heat-mapping:** [name any heat-mapping tool you use, or omit this bullet if none].
- **Email and CRM tracking:** [name any tool that places tracking pixels in emails, or omit this bullet if none].

These technologies may collect information about your interactions with the Service, including page views, navigation patterns, click events, device and browser information, IP address, approximate location derived from IP, referrer information, and similar data. The data collected by these technologies may be transmitted to and processed by the third-party providers listed above, in some cases on servers located outside your country of residence.

**Consent through use.** By accessing the Service and continuing to use it, you acknowledge and consent to the use of these tracking technologies and to the collection, transmission, and processing of data described in this Privacy Policy. If you do not consent, do not use the Service.

**Optional opt-outs.** You may control or limit certain optional tracking through:

- Standard browser controls, including cookie blocking and Do Not Track signals;
- Our cookie preferences interface where available at [URL or in-product location];
- The opt-out mechanisms made available by the third-party providers we use, including [link to Google Analytics opt-out, link to Meta privacy controls, etc.].

Your election to limit optional tracking does not affect your ability to use the Service.

## Section [X+1]. Disputes Regarding Data Handling

Any dispute, claim, or controversy arising under or relating to the collection, use, sharing, processing, or retention of data under this Privacy Policy is governed by the dispute-resolution provisions, including the pre-dispute notice requirements, informal resolution requirements, arbitration agreement, class-action waiver, governing law, and venue, set forth in the Terms of Service. By using the Service, you agree that any such dispute will proceed in accordance with those provisions and will not be brought as a class, collective, consolidated, or representative action.

## Section [X+2]. Substantiation of Data-Handling Claims

If you believe your data has been collected, used, shared, or processed in violation of this Privacy Policy or applicable law, you must provide us with all of the following as part of your pre-dispute notice under the Terms of Service:

(a) a complete, unedited copy of the data forming the basis of your claim;

(b) a detailed written explanation specifying the nature of the alleged violation, the date(s) on which it occurred, the URLs accessed, the device and browser used, and the IP address(es) used to access the Service if known;

(c) the legal theory or theories on which the claim is based; and

(d) a description of the harm alleged.

This requirement is intended to enable a meaningful investigation of any alleged violation and shall not be construed to limit any rights you have under applicable law.

## Section [X+3]. Jurisdiction-Specific Rights

Depending on your jurisdiction, you may have additional rights regarding your data, including the right to access, correct, delete, or port your personal information, and the right to opt out of certain processing activities. These rights are described in the jurisdiction-specific sections below [or: at <link>]. Exercise of these rights is governed by the procedures specified in those sections, not by this Section [X+2].

[Insert your existing CCPA/CPRA, GDPR, UK GDPR, and other jurisdiction-specific sections here, unmodified.]

---

## Integration notes for drafters

- **Audit before publishing.** Before listing tracking technologies, audit your actual tag-management configuration. Naming pixels you don't use, or omitting pixels you do, undermines the disclosure. Use a tag inspector tool (browser extensions exist for this; tag management platforms expose the configuration directly) and reconcile against your Privacy Policy.
- **Quarterly review cadence.** Tracking technologies change frequently as marketing teams add and remove tools. Review the disclosure quarterly. A stale Privacy Policy is worse than a generic one.
- **Coordinate with cookie banner.** If you have a cookie banner, the categories disclosed there must match the Privacy Policy. Inconsistencies between cookie banner and Privacy Policy are a common mill target.
- **EU/UK exposure.** GDPR/UK-GDPR consent is opt-in, not continued-use. The continued-use-as-consent framing in this template does not satisfy GDPR. If you have material EU/UK exposure, your jurisdiction-specific sections (Section [X+3]) need to override the general U.S. framing for those users.
- **California exposure.** CCPA/CPRA "sale" and "sharing" disclosures are required for many businesses. The Section [X+3] reference is where those disclosures should live, not in the general tracking-technologies section.
- **Tier selection.** Section [X+1] (cross-reference to TOS dispute resolution) is high-confidence and should always be included. Section [X+2] (substantiation of data-handling claims) is high-confidence as a fact-development requirement. Section [X] (specific tracking-technology disclosure) is high-confidence and is the most operationally important section in this template.

## Review checklist before publishing

- [ ] You have audited your actual tag-management configuration.
- [ ] Every tracking technology in active use is named in Section [X].
- [ ] No tracking technology is named that is not actually in use.
- [ ] The cookie banner (if any) is consistent with Section [X].
- [ ] Section [X+1] is consistent with the dispute-resolution provisions in the TOS template at [`templates/tos-dispute-resolution.md`](tos-dispute-resolution.md).
- [ ] Jurisdiction-specific overrides are in place for EU/UK/California users as applicable.
- [ ] Counsel has reviewed.
