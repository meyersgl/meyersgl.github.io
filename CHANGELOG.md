# Changelog

Newest first. Each entry lists what changed and which decision records it follows.

## Unreleased

### Wealth tax constitutional safeguards (decision 0048)
- Chapter 2: Section 2.1 adds prompt review (three-judge court, direct appeal to the Supreme Court) with wealth tax collections held unspent until the Court rules and refunded with interest if the tax is struck down; the exit tax now taxes only gain, as a deemed sale under 26 U.S.C. 877A, instead of 40 percent of net worth; Appendix A is named as the backstop. Section 2.13 states the *Pollock* and *NFIB v. Sebelius* point, the basis argument, and the political cost; new source [11].
- Chapter 27: Section 27.5 bars any transfer or draw from wealth tax receipts until the Supreme Court has ruled.
- Appendix A: an amendment allowing an unapportioned tax on net worth is listed among future considerations, to be proposed if Section 2.1 is struck down.
- Data: `data/revenue-estimates.csv` notes that the published wealth tax estimates include a 40 percent exit tax on net worth, unlike the platform's gain-based exit tax.

### Reviewer comments
- Appendix E.6: Erik M. Jensen (Case Western Reserve University) credited for his review of the wealth tax under the Direct Tax Clause and the Sixteenth Amendment; the introduction now covers legal risks as well as estimates. His full comment and the platform's response are published in `reviews/2026-12-08-jensen-wealth-tax.md`. Thanks to Professor Jensen for his review.
- Appendix E.6: a follow-up comment from Professor Jensen (December 11) that appreciation, once taxed, can be income only once, logged as a further reason the wealth tax cannot rely on the Sixteenth Amendment. No change to Section 2.1.

### Universal Health Insurance: patient rights, administration, and market integrity (decision 0047)
- Chapter 5: new Sections 5.4 (Patient Coverage Rights: statutory benefit floor, Coverage Standards Board, prior-authorization limits, appeals and enforcement), 5.5 (public administration with an ownership firewall and a public pharmacy benefit), 5.6 (public data, no gag clauses, conflict-of-interest and marketing rules), and 5.7 (medical debt credit-reporting ban and one-time debt relief), each with an honest limit.
- Chapter 5: Section 5.1.3 adds phased site-neutral payment and payment in full; Section 5.1.5 funds workforce programs and a primary-care floor from the Trust Fund from Phase 1; Section 5.1.6 makes the Phase 1 buy-in offer the UHI benefit, corrects Medicare Advantage overpayments now, and closes Medicare Advantage at universal enrollment.
- Chapter 9: new Section 9.2.7 separates health insurers from pharmacy benefit managers and pharmacy benefit managers from pharmacies, and bars insurers from favoring practices they own.
- Chapter 27: Section 27.3 lists Medicare Advantage payment corrections as returned to Medicare's trust funds; Section 27.4 assigns one-time medical debt relief to the 10 percent carbon General Fund share; Section 27.9 adds capacity gates for UHI phases.
- White paper (Universal Health Insurance): new sections on patient coverage rights, administration without middlemen, and medical debt relief; public pharmacy benefit, site-neutral payment, Phase 1, capacity gates, trade-offs, limitations, and sources updated to match.
- Data: `data/revenue-streams.yml` adds the Medicare Advantage corrections stream; `data/costing.csv` adds one-time medical debt relief (not yet estimable).

### Restore platform Markdown source
- Restores the `platform/` Markdown master source (chapters, front matter, appendices, conclusion, and `build-order.txt`), removed by mistake when the landing page moved to its own repo. `build/build.sh` and the validators need these files. The old `platform/index.html` page stays removed, since the platform page now lives at the site root.
- Fixes the site's link to Chapter 27, which pointed at the removed files.

### Correction: Universal Health Insurance cost benchmark
- Corrects the Universal Health Insurance cost benchmark after review by the author of one of the cited estimates: comparable plans would add at least $32.6 trillion to $38.8 trillion to federal spending over ten years before long-term care, and more with it.
- Website: version reference updated to v1.3.2. The Fiscal Discipline section now points to Appendix E.
- Appendix E: overlap warning added above the E.1.1 aggregate revenue table.

### Reviewer comments
- Appendix E.6: Charles Blahous (Mercatus Center) credited for identifying that the platform misdescribed his 2018 single-payer estimate; credit added to decision 0038. Thanks to Dr. Blahous for his review.

### Build workflow
- `.github/workflows/build.yml` moves to the Node 24 versions of its actions: `actions/checkout@v7`, `actions/upload-artifact@v7`, and `softprops/action-gh-release@v3`.

### Data notes
- data/costing.csv: the eldercare note now says its cost is part of the long-term care benefit, which the Universal Health Insurance cost figure leaves out.

### Release skill
- New `.claude/skills/release/SKILL.md`: the release steps (version bump, changelog, tag, Build editions, PDFs into `docs/`, live link check) with three confirmation stops.

### Release date correction
- CHANGELOG.md and CITATION.cff: the v1.3.2 release date now reads November 20, 2026, the date of the `v1.3.2` tag, instead of November 23, 2026.

## v1.3.2 Correction (November 20, 2026)

### Summary
- Universal Health Insurance cost benchmark corrected after review by the author of one of the cited estimates: comparable plans would add at least $32.6 trillion to $38.8 trillion over ten years before long-term care, and more with it (Appendix E, the UHI white paper, the executive summary, and a correction note in decision 0038).
- `data/costing.csv`: the UHI row carries the corrected range, and the rural stabilization, Medicaid transition, and eldercare rows note that their costs are included in the UHI figure and not counted separately.
- `REVIEW.md` adds a Frontier AI question to the review guide.

### Corrected Universal Health Insurance cost benchmark
- Appendix E (revenue row, cost row, Section E.4 table and text) and the Universal Health Insurance white paper: the Mercatus estimate is a $32.6 trillion to $38.8 trillion range that excludes long-term care, with $32.6 trillion as a minimum; the Urban Institute's $34 trillion includes a long-term care benefit. The plan's cost is now stated as at least $32.6 trillion to $38.8 trillion before long-term care, and more with it. New white paper sources [6] to [8]. Correction note added to decision 0038.
- Executive summary: the Universal Health Insurance cost now reads at least $32.6 trillion to $38.8 trillion before long-term care, and more with it, matching Appendix E.4.
- Appendix E source column and data/costing.csv now match the corrected range.
- `data/costing.csv`: the rural health stabilization, Medicaid transition, and eldercare rows now say their costs are included in the Universal Health Insurance cost figure and not counted separately.

### Review guide
- `REVIEW.md` adds a Frontier AI question (capability tiers, open weight models, and the oversight design) and fixes a stray comma.

## v1.3.1 Review Update (November 16, 2026)

### Summary
- First outside review: Appendix E.6 reviewer log; Social Security white paper adds Dynamic Effects and the Growth Trade-Off and names an unscored fallback for the remaining gap (decisions 0040 and 0041).
- Honest Limits audit complete: every substantive chapter and appendix has an Honest Limits section.
- Every program now has a funding source in Section 27.4 (decision 0042); immigration removal and detention standards (0043); fraud recoveries follow Chapter 27 (0044); Chapter 1 parameters and a 4 percent nominal GDP level target (0045, 0046).
- All PDFs reissued as v1.3.1; the v1.3 PDFs remain in docs/.

### Integrity audit decisions and Honest Limits, part 2 (decisions 0042–0046)
- Chapter 1: 4 percent nominal GDP level path (0046); spending cap at the enactment-year share of GDP, recession-valve inflation threshold, and a Reserve target of 3 percent of GDP (0045); new Section 1.4 Honest Limits.
- Funding sources for previously unmapped programs in Section 7.4 and Chapters 14, 17, and 22, added to Section 27.4 (0042).
- Chapter 17: new Section 17.2.1, removal by the Civil Immigration Administration and detention by individualized finding with statutory standards enforceable by detained people and state attorneys general (0043); new Section 17.6 Honest Limits.
- Section 14.4: recovered funds return to the originating program, matching Section 27.3 (0044); new Section 14.8 Honest Limits.
- New Honest Limits in Chapter 7 (Section 7.5) and Chapter 22 (Section 22.12). Every substantive chapter and appendix now has an Honest Limits section.

### Honest Limits audit, part 1
- New Honest Limits sections in Chapter 11 (Section 11.3), Chapter 25 (Section 25.12), and Appendix A.
- Section 27.12 no longer says the edition has no dollar estimates; it points to Appendix E.

### Repository guide
- New CLAUDE.md with working rules for local changes.

### Social Security fallback option (decision 0041)
- White paper, Open Policy Question: names one unscored fallback for the remaining gap, slower benefit growth for the highest lifetime earners paired with a strong minimum benefit; rules out a flat or mostly flat benefit; lists universal retirement accounts as an open question, as a supplement only. New question 9 for economists.
- White paper, Dynamic Effects: the no-benefit-credit design makes the added contribution above the current maximum a pure tax on work.
- Section 26.6 updated to match. Appendix E.6: two new entries from Andrew G. Biggs. `REVIEW.md` Social Security question extended.

### Reviewer comments (Appendix E.6)
- New Appendix E.6 logs outside reviewers' comments, paraphrased with permission, alongside the platform's response and a status.
- First entries: Andrew G. Biggs (American Enterprise Institute), on the remaining Social Security gap (open) and on dynamic effects of tax-only reform (addressed by decision 0040). Thanks to Dr. Biggs for his review.

### Social Security dynamic effects (decision 0040)
- Social Security white paper: new section, Dynamic Effects and the Growth Trade-Off, comparing the plan with the Penn Wharton Budget Model's 2026 tax-only and benefit-only packages, the wage pass-through loss to income and Medicare taxes, and the competing claim on top-end tax room. Known Limitations and Questions for Economists updated. Duplicate source number [7] fixed (the Chief Actuary's score is now [9]).
- Section 26.6: the estimates are conventional; dynamic effects and the General Fund offset are not counted.
- Section 2.13: new honest limit on Social Security's use of top-end tax room.
- Appendix E: E.4 states the scoring method (Chief Actuary, not CBO) and that stable General Fund revenue is somewhat overstated by the uncounted offset; new E.5 honest limit; Social Security revenue row notes no dynamic or offset estimate.
- `REVIEW.md`: the Social Security question now asks for a dynamic score and the offset.

### Review setup
- New `REVIEW.md` guide listing where expert review is most needed, how to submit, the evidence standard, and disclosure and credit.
- New issue template for cost or revenue estimate challenges; `CONTRIBUTING.md`, `README.md`, and the website point reviewers to the guide.

## v1.3 Costed Edition (November 13, 2026)

### Summary
- New Appendix E compares every program with comparable published cost and revenue estimates (not independent scores) and runs a tier-by-tier affordability test and trust-fund balance tests.
- Final results: stable General Fund revenue of about $1.2 to $1.8 trillion over ten years plus a smoothed wealth-tax transfer of about $0.5 to $2.2 trillion, against about $3.5 to $5.1 trillion for all four tiers and the fixed-budget expansions. The favorable case funds every tier; the conservative case funds tier 1, homelessness vouchers, and K-12 equity funding, and the rest waits until revenue grows. Social Security's reforms close an estimated 60 to 70 percent of its 75-year shortfall. Universal Health Insurance contribution rates are left for expert review.
- Social Security white paper updated for the 2026 Trustees Report and the new investment-income contribution; all three white papers reissued as v1.3.
- Entries below are newest first. Figures in earlier entries were interim results, superseded by later ones.

### Cleanup (decision E5)
- Release: version 1.3 across the front matter, summaries, white papers, CITATION.cff, README, and website.
- Chapters 3, 4, and 7 no longer restate phase-in step numbers; they point to Section 27.9, which alone sets the order.
- Honest limits checked for uncited figures; Section 2.13 now cites the IRS interim guidance on the corporate minimum tax.

### Fixed-budget ceilings (decision 0039)
- Fixed-budget expansions now begin only after tiers 1 and 2 are fully funded, ahead of tier 3, never from the wealth-tax transfer (Section 27.9, Appendix B).
- Annual ceilings, indexed: research $8 billion (Section 18.2.1), national service $1.25 billion (Section 25.2), farm risk enhancements $3 billion (Section 10.1.8), public housing developer operations $1 billion (Section 8.1.4), state rent stabilization grants $500 million (Section 8.2.6); about $137 billion over ten years.
- Appendix E E.2.2 and E.3 updated; chapter funding notes and the Executive Summary aligned.

### Executive Summary and UHI white paper (decision 0038)
- Executive Summary aligned with the current platform: preschool for four-year-olds, childcare caps, eldercare in UHI, paid leave benefit, training cap, student-loan terms, homelessness and eviction prevention, full tier 1 list, the wealth-tax exception, new Federal Tax Fairness and What the Costing Shows sections.
- UHI contribution rates left for expert review: the white paper's Financing Framework and Open Policy Questions now set out the scale, constraints, and questions for reviewers.

### Social Security contribution and paid leave benefit (decision 0037)
- Section 2.7.5 is now a 12.4% Social Security contribution on investment income above $1 million (new Section 26.2.4), paid to the Social Security trust funds. Top rate on gains and dividends: 55.8%. Remaining 75-year Social Security gap: about 1.3% to 1.7% of taxable payroll.
- Section 3.3: paid leave replaces 90% of wages up to half the national average weekly wage and 50% above, up to about $1,500 a week, indexed. Implied rate about 0.6% to 1.0% of taxable payroll.
- Appendix E rerun: stable General Fund revenue about $1.2 to $1.8 trillion; in the conservative case eviction prevention and preschool now wait.

### Trust fund balance tests (Appendix E.4)
- Universal Health Insurance: comparable estimates of $32.6 to $34 trillion in added federal spending over ten years; contribution rates not yet set, so balance is not yet demonstrable.
- Paid Leave: balanced by design; implied rate about 0.5% to 2.9% of taxable payroll.
- Social Security: eliminating the cap (Section 26.2.1) closes about 58% of the 4.42% 75-year deficit, leaving about 1.9% of taxable payroll. Section 26.6 updated with the Chief Actuary's score and the 2026 Trustees Report.

### Eldercare and Disabled Access Credit (decision 0036)
- Eldercare is now part of the Universal Health Insurance long-term care benefit, with room-and-board caps and caregiver support (Sections 3.4, 5.1.1, 27.4). Tier 2 no longer has an eldercare step (Section 27.9, Appendix B, Executive Summary).
- Disabled Access Credit: digital accessibility covered and the spending limit doubled to $20,500 (Section 13.5.1).

### Remaining estimates (P4)
- Student-loan reform estimated at about $400 to $900 billion, universal housing vouchers at about $300 to $750 billion, and the Disabled Access Credit expansion at about $1 to $10 billion (platform arithmetic, low confidence). Every General Fund program is now estimated: the favorable case funds every tier with about $1.4 trillion to spare; the conservative case is about $3 trillion short.

### Tier 3 order and training cap (decision 0035)
- Section 27.9: tier 3 is now K-12 equity funding, then tuition-free college, then student-loan reform, with a narrow wealth-tax exception that lets the smoothed transfer start tier 3 while a tier 2 step waits only for stable revenue.
- Section 3.6.9: training and apprenticeship cap set at $5 billion a year, indexed.
- Chapter 7 funding note, the Executive Summary, and Appendix E updated. Conservative case now also funds K-12 equity from the wealth-tax transfer.

### Top-earner revenue (decision 0034)
- Section 2.1 redesigned on the Ultra-Millionaire Tax Act: 2% of net worth above $50 million, 3% above $1 billion, 40% exit tax. Section 2.3 now covers valuation of illiquid assets.
- Smoothed wealth-tax transfer to the General Fund for tiers 3 and 4 only, once the Sovereign Wealth Reserve is at its target (Sections 1.3, 27.3, 27.5, 27.9).
- New Section 2.6.1 (pass-through deduction phased out above the top bracket), Section 2.7.5 (10% surtax on investment income above $1 million), and fixed funding for the enforcement division (Section 2.4).
- Sections 2.7.4, 2.11, 2.12, and 2.13, the definitions, the Executive Summary, and `data/revenue-streams.yml` updated.
- Appendix E: stable General Fund revenue about $1.5 to $2.5 trillion; affordability test rerun. Conservative case now funds all of tier 1 and tier 2 through preschool; favorable case funds tiers 1 and 2 and likely tier 3.

### Preschool and childcare phase-in order (decision 0033)
- Tier 2, step 3 split into step 3, universal preschool, and step 4, the childcare cost caps. Eldercare cost caps move to step 5.
- Section 27.9, Appendix E, and the Executive Summary updated.

### Child Tax Credit phase-in order (decision 0032)
- Tier 1, step 3 (Child Tax Credit) split into step 3, full refundability, and step 4, the young child supplement.
- Training and the Disabled Access Credit move to step 5.
- Sections 3.6.9, 4.2.2, 4.8, 4.9, 27.4, and 27.9 and the Executive Summary updated.

### Appendix E: Costing and Affordability (P4)
- New Appendix E and costing data (`data/costing.csv`, `data/revenue-estimates.csv`).
- General Fund revenue: illustrative range of about $860 billion to $1.2 trillion over ten years (not additive). Chapter 2 honest limit updated.
- Tier 1 cost estimates and first affordability test: steps 1 to 3 funded in both cases.
- Tier 2 cost estimates and affordability test: under favorable assumptions tier 2 steps 1 to 3 (homelessness vouchers, eviction prevention, universal preschool) are funded if the training cap is no more than about $125 billion; childcare caps ($460 to $700 billion) wait; eldercare caps not yet estimable.
- Tier 3 cost estimates: tuition-free public higher education ($700 to $800 billion) and K-12 equity funding ($360 to $400 billion) wait in both cases; student-loan reform not yet estimable. Estimated tier 1 to 3 costs (about $2.6 to $3.3 trillion) are roughly two to four times identified General Fund revenue.

## v1.2 Complete Edition (November 13, 2026)

### Release
- Full Platform, Executive Summary, One Pager, and all three white papers issued as v1.2 in `docs/`; v1 and v1.1 PDFs retained.
- Title page, version history, citation file, and website updated to v1.2.
- The Universal Health Insurance white paper's benefit line was updated for Chapter 6. The Social Security and Frontier AI papers are reissued with no change in substance.
- Pre-release audit fixes:
  - Chapter 8 funding table now uses the fixed-budget rules instead of "placed by implementing legislation";
  - funding-role notes added to Chapters 3, 5, 7, 10, 18, and 25, pointing to Section 27.9;
  - Executive Summary gains a Reproductive Health section (including foreign assistance) and a corrected phase-in paragraph;
  - PDF tables no longer split a row across pages;
  - PDF metadata records the version, and the README names v1.2 as current;
  - Executive Summary states that the Senate rules bind every future majority and mentions the Disabled Access Credit;
  - Executive Summary describes oversight as statutory duties and legislative-branch review, and mentions the Paid Leave Trust Fund;
  - One Pager adds income security, paid leave, homelessness, civil rights, and officer accountability, and says programs *must* be costed before taking effect.

### Chapter 2: Federal Tax Fairness (decision 0022)
- New Sections 2.6 to 2.13:
  - restored 39.6% top rate
  - capital gains and dividends taxed at ordinary rates above $1M
  - carried interest taxed as ordinary income
  - gains taxed at death above a $5M per person exclusion, with deferral for family farms and businesses
  - a rule that no gain is taxed twice
  - a 60% ceiling on the combined federal rate on wages
  - corporate minimum tax raised to 21%, with research and production credits protected
  - estate tax exemption of $5M (indexed) at 40%, with avoidance tools closed
  - proposed rates published subject to scoring
  - the combined-rate table required by Section 27.11
  - an honest-limits section
- Section 5.1.2 and Sections 27.11 and 27.12 updated to point to Chapter 2 and the wage ceiling.

### Chapter 4: Income Security & the Safety Net (decision 0023)
- New Sections 4.1 to 4.9:
  - a 50% combined phase-out limit, one application, and an annual cliff report
  - a fully refundable Child Tax Credit with a $1,000 supplement for children under 6
  - an expanded EITC for workers without children
  - federal minimum standards for unemployment insurance, with automatic extended benefits in recessions
  - SNAP work-expectation exemptions for people with disabilities and caregivers, automatic verification, and a 90-day grace period
  - SSI asset and income reforms, and a Disability Insurance earnings offset
  - repeal of the Medicaid work requirement and a voluntary UHI Partnership Compact
  - a funding table and honest limits
- Section 27.9 now sets the General Fund priority order (income security, then preschool and childcare, then tuition-free college). Sections 27.3 to 27.5, 1.3 and 5.1.6 updated to match.
- Executive Summary: new Income Security section and the phase-in order.

### Chapter 13: Civil Rights & Equal Protection (decision 0024)
- New Sections 13.2 to 13.9:
  - Voting Rights Act restoration: a private right to sue, a vote-denial test, an evidentiary standard for intent in dilution cases, race-neutral remedies, known-practices preclearance, and timely-relief rules
  - protected traits listed separately, with statutory definitions, across six areas of law
  - disparate impact codified
  - religious liberty limits, including that for-profit corporations do not exercise religion (reversing *Hobby Lobby*)
  - digital and AI accessibility, *Olmstead* written into statute, accommodation reforms, and an end to subminimum wages
  - pay data, salary ranges, and equal-pay proof rules
  - enforcement designed to work under *Slaughter*, with no forced arbitration
  - a funding table and honest limits
- Cross-references:
  - Section 12.4: multi-member districts as a Voting Rights Act remedy
  - Appendix A: an affirmative right to vote
  - Appendix C: three new rows
  - Sections 27.4 and 27.9: Disabled Access Credit in tier 1
  - Section 5.1.7: the long-term care benefit must include home- and community-based services
- Executive Summary: new Civil Rights section.

### Scope page and honest limits (decision 0003)
- New Scope page in the front matter:
  - published white papers;
  - forthcoming white papers;
  - what this edition does not yet include.
- Forthcoming papers README synced.
- Honest-limit notes added to every High Resistance plank that lacked one:
  - Sections 3.4, 5.2, 9.2, 10.1, 12.4, 18.6;
  - Sections 20.2, 20.3, 20.5, 20.6;
  - Sections 21.4, 21.5, 21.9;
  - Sections 24.2, 24.7, 24.8;
  - a zoning and ownership bullet in Section 8.5;
  - evaluation and liability limits in Section 19.8.

### Part VIII: Reproductive Health in Foreign Assistance (decision 0031)
- New Section 23.5.4:
  - Helms Amendment and annual rider repealed, with a host-country law rule;
  - post-abortion and emergency care always covered;
  - statutory ban on Mexico City-type policies;
  - Kemp-Kasten kept with published reasons;
  - Siljander kept;
  - protection from annual riders;
  - day-one "Helms as written" and notice-and-comment repeal of the 2026 rules;
  - honest limits.
- Section 6.1 pointer, Appendix B (vehicle table, first 100 days), and Appendix C updated.

### Appendix B: Implementation & Legislative Strategy (decision 0030)
- New Appendix B:
  - the legislative constraint (filibuster, reconciliation, the Byrd rule);
  - a Senate rules reform: majority for paid-for bills, a declining threshold for others, minority amendment rights, repeal symmetry, CBO/JCT qualification;
  - a legislative path for each plank;
  - three first-year tracks;
  - limited first-100-days executive action;
  - General Fund phase-in;
  - honest limits.
- Section 27.9:
  - eldercare caps added to tier 2;
  - tier 3 now tuition-free college, then student-loan reform, then K-12 equity;
  - new fixed-budget program rules.
- Paid leave moves to a Paid Leave Trust Fund financed by a payroll contribution on wages up to a wage base:
  - Section 3.3 updated;
  - Section 2.8 ceiling list and Section 2.12 table updated;
  - Sections 27.3 and 27.4 updated.
- Legal Classifications: [Statute] definition corrected and [Senate Rule] added. Executive Summary updated.

### Chapter 16: Officer Accountability (decision 0029)
- Section 16.9 rewritten as one accountability system:
  - qualified immunity ended for state and local officers (16.9.1);
  - a statutory cause of action against anyone acting under color of federal law (16.9.2);
  - Federal Tort Claims Act repairs (16.9.3);
  - authorized state remedies limited to the federal constitutional standard (16.9.4);
  - a $25,000 indexed personal share with no indirect reimbursement (16.9.5);
  - a two-year transition (16.9.6);
  - public settlement reporting (16.9.7).
- New Sections:
  - 16.13 Civil Rights Risk Reduction Grants;
  - 16.14 pattern-or-practice enforcement;
  - 16.15 funding;
  - 16.16 honest limits;
  - a Sources list.
- Section 27.4, Appendix C, and the Executive Summary updated.

### Chapter 4: Reversing the 2025 SNAP cuts (decision 0028)
- Section 4.5.1 exemptions:
  - restores the exemptions for people experiencing homelessness, veterans, and former foster youth;
  - broadens the caregiver exemption to any child under 18.
- Section 4.5.2 accepts homeless-services records, provider statements, or self-statement.
- Section 4.5.4 restores the 50% federal share of administrative costs.
- New Section 4.5.5 restores:
  - Thrifty Food Plan re-evaluations;
  - utility and internet deductions;
  - SNAP-Ed.
- New Section 4.5.6 restores eligibility for refugees, asylees, and other pre-2025 qualified immigrants.
- Honest limits and Executive Summary updated.

### Chapter 8: Housing & Homelessness (decision 0027)
- Rent caps moved to a new Section 8.2, Anti-Gouging Rent Stabilization:
  - inflation plus 5%, never more than 10%, for landlords with 50 or more units
  - enforced through depreciation, like-kind exchange, and federally backed loan conditions
  - vacancy reset, just-cause eviction, fair-return petitions
  - tenant lawsuits, state attorney general enforcement, and IRS rent-roll matching
  - grants for state and local caps
- New Section 8.3, Ending Homelessness:
  - Housing First in statute with a 70% permanent housing floor
  - recovery housing as a choice
  - voucher guarantee for people experiencing or at imminent risk of homelessness
  - "adequate offer" conditions on encampment enforcement
  - a due-process floor for civil commitment
  - emergency rental assistance, right to counsel, and eviction-record sealing
- New Sections 8.4 (funding) and 8.5 (honest limits). Former Sections 8.1.6 and 8.1.7 are now 8.1.5 and 8.1.6.
- Sections 27.4 and 27.9 updated: housing vouchers and eviction prevention lead tier 2, and a new tier 4 holds universal vouchers. Appendix C and the Executive Summary updated.
- Decision index (decisions/README.md) brought up to date through 0027.
- After review: added a supportive-services standard to Section 8.3.1, tied the adequate-offer accessibility rule to the ADA and Section 504, deferred tier ordering in Section 8.4 to Section 27.9, and sourced the chronic homelessness figure to CRS.

### Chapter 6: Public Coverage and Conscience (decision 0026)
- New Section 6.2, Public Coverage of Abortion Care:
  - Universal Health Insurance covers abortion care for any reason through 24 weeks and 6 days
  - after that, coverage for life or health, fatal fetal conditions, and rape or incest
  - rape and incest covered at any lawful point, with no reporting requirement
  - a request-date rule, early diagnosis at no cost, and written notice of the 24-week date
  - Hyde and related domestic riders ended, with benefits under a permanent appropriation
  - interim Medicaid coverage at 100% federal cost
- New Section 6.3, Conscience, Patient Information, and Emergency Care:
  - individual conscience protection, with duties attached
  - an enforceable right to know one's options, with a written referral to at least two providers and a required statement
  - institutional limits that match Chapter 13
  - EMTALA stabilizing treatment written into statute, explicitly including abortion care
  - protection for clinicians: no legal review before emergency care, preemption of state penalties, removal to federal court, and attorney fees
  - pharmacy duties
  - protection in both directions, with private enforcement
- New Section 6.4, Honest Limits (replaces 6.1.5)
- Section 5.1 and the UHI white paper's benefit line now point to the coverage terms in Section 6.2

### Chapter 3: Technology and AI at Work (decision 0025)
- New Section 3.6 (3.6.1 to 3.6.12):
  - a human decision-maker for firing, discipline, and deactivation
  - notice, explanation, and data access
  - annual bias audits by vendors, with shared responsibility
  - surveillance limits, with an accessibility exception
  - 90 days' notice of technological change, and bargaining over it
  - Universal Adjustment Assistance: wage insurance paid from unemployment trust funds, training, and 90-day layoff notice
  - BLS indicators of AI effects on jobs, with an apprenticeship trigger
  - a shared, capped funding amount in tier 1, step 4
  - no tax on automation
  - enforcement, a minimum standard that does not preempt stronger state laws, and honest limits
- Cross-references updated: Sections 3.5.2, 4.4.2, 4.8, 13.5.2, 19.6, 27.4, and 27.9
- Executive Summary: new Technology and Work section

## v1.1 Consistency Edition (November 12, 2026)

### Correction (November 12, 2026)
- Tables were broken in the first v1.1 PDFs of the Full Platform and the Frontier AI Governance paper, because build/reference.docx was missing the table styles the build uses. Those styles are now added and both PDFs reissued under the same filenames. The text did not change. The Full Platform drops from 132 to 104 pages because the tables are now laid out properly.

### Release
- Version 1.1 PDFs of the Full Platform, Executive Summary, One Pager, and the three white papers added to docs/ (the v1 files stay in place).
- Executive Summary and One Pager now kept as markdown in summaries/. The summary renames the Millionaire Fair-Share Tax to the Extreme Wealth Fair-Share Tax, replaces the revenue list with the one-use-per-stream rule from Chapter 27, and aligns the Social Security, health, and AI descriptions with the white papers.
- Build now renders PDFs from the Word files with LibreOffice so they keep the Word styling, with the table of contents refreshed (build/docx2pdf.py).
- Title page, Document Information, Version History, white-paper front matter, CITATION.cff, and the website edition notes updated to v1.1.

### Design rules and settled decisions (P2c)
- New shared definitions: Dominance Threshold, Strategic Protection Test, Coordinated Review Standard, Capital Investment vs. Recurring Obligation, and Hosted vs. Open-Weight Models. The Living Wage definition is now the benchmark for the wage percentage in 3.1.
- Competition rules are conduct-based. Extra platform duties (9.2.2, 9.2.3, 9.2.5), housing investor limits (8.1.3), and farmland review (10.1.5) apply only above the Dominance Threshold.
- Tariffs (11.2.2) require authority expressly granted by Congress and must meet the Strategic Protection Test, citing *Learning Resources v. Trump*. Trade protection, the critical-supplies list, domestic-production preferences, and defense sourcing must also meet the test.
- Independent bodies redesigned after *Trump v. Slaughter*: GAO conducts ten-year reviews; Inspector General removal requires 30 days' notice and acting IGs come from career deputies; a congressional ethics office plus enforcement in the courts replaces the executive-branch commission; career prosecutors are protected; the U.S. Sentencing Commission conducts sentencing review; Innovation Fund awards go through peer review; the critical-supplies list is recommended by a national-laboratory office and issued by rule (decision 0021).
- 23.2: offshore balancing narrowed to no new permanent bases without congressional authorization, plus burden-sharing and force-posture reports. Ending regime change stays core (decision 0002).
- 24.12: defense held roughly flat after inflation; procurement savings are reinvested in defense and not counted as platform financing (decision 0012).
- 14.2.5 one-in-one-out is limited to paperwork; 14.5 pilots are required only for untested designs.
- Legal tags: 12.5 is flagged Constitutionally Contested with an honest-limit note; 12.7 is tagged Statute / Constitutional Amendment; the new flag is added to Legal Classifications; Appendix A's list of future amendments is reconciled with 15.11.
- New Appendix C: Institutional & Regulatory Design Standards.

### Deduplication (P2b)
- The congressional stock-trading ban and insider-trading penalties move from 12.7 into 15.2.4, alongside the other ethics rules. 12.7 becomes Campaign Finance Reform.
- Permitting now has one rule, in 21.9: review is not weakened, and delays are cut through staff, coordination and timelines. Section 20.6 (energy infrastructure) and 8.1.2 (housing) now apply that rule instead of restating it.
- Supply chains: 21.8 and 24.3 point to the central program in 21.6 (and 21.5).
- Space: 18.9.2 covers research partnerships only; space security programs are governed by 24.8.
- National service: because public tuition is already free, the service benefit now covers living costs, apprenticeships, certifications, graduate study, and student-loan repayment. Participants get health coverage through Universal Health Insurance.
- Principles: the Final Clause now refers to all ten Governing Principles rather than a partial list of five. The Statutory Interpretation Principle keeps its ranked order and now says it ranks Governing Principles for resolving statutory ambiguity.
- A one-page Platform Overview replaces the 415-line Executive Summary that was embedded in the platform. The standalone Executive Summary is unchanged.

### Structure (P2a)
- The platform now uses the v1.1 structure of 27 chapters in nine Parts (decision 0003). Front matter comes first: Executive Summary, Legal Classifications, Governing Principles (formerly Appendix A), and Definitions. The v1.0 Appendix B is now Appendix A.
- Chapter 9 is split up: its foreign-policy section moves to Chapter 23, immigration to Chapter 17, and prisons, cannabis and addiction courts to Chapter 16. Its guiding principle becomes the Part V introduction. The duplicate sections on private prisons (old 9.5 and 10.6) and on citizenship pathways (old 9.4 and 11.2.5) are each merged into one.
- Sections moved: tax measures (old 1.4–1.8) to the new Chapter 2, Federal Tax Fairness; welfare-cliff reform to the new Chapter 4; health, reproductive health, education, and housing into their own chapters; privacy and right to repair to Chapter 9; public broadband to Chapter 21; STEM education to Chapter 7; strategic domestic production becomes 21.6.1 under the supply-chain program. Science and Space are combined into Chapter 18.
- Chapter 13, Civil Rights & Equal Protection, is created with its guiding principle. Its statutory provisions are scheduled for v1.2.
- Every section number and cross-reference is updated. New Appendix D maps each v1.0 section to its v1.1 location.
- No policy wording changes, apart from the two merges above.

### White-paper updates (P1)
- All three white papers are now marked as v1.1 working drafts. The v1.0 PDFs in `docs/` are unchanged.
- Universal Health Insurance: wealth-tax revenue is no longer a backstop for health financing (decision 0004).
- Frontier AI Governance: the institutional home (Commerce/NIST) and federal–state roles (a federal floor, plus one national incident-reporting standard) move out of Open Questions and into the proposal, with *Trump v. Slaughter* and Executive Order 14365 cited (decision 0013). The July 2026 incident is updated from the later post-incident reports: about 1,200 agents, and a second affected organization.
- Social Security: the benefit-credit maximum keeps rising with wages (decision 0010). The baseline now explains that most of the deficit increase comes from lower revenue from taxing benefits after the 2025 reconciliation law, plus a lower fertility assumption.

### White-paper alignment (P1)
- Chapter 3, sections 3.2–3.4: Universal Health Insurance matched to its white paper. Changes: a two-layer structure with supplemental insurance; 17 covered categories; no copays or deductibles; a long-term care actuarial study; Trust Fund financing; a statutory Medicare-based fee schedule with a legislative-branch advisory commission; appeals decided by administrative law judges; four implementation phases; an honest-limit note. Drug pricing now includes national negotiation and regulatory exclusivity layered on top of patents. Rural stability now includes grants and minimum service guarantees (decisions 0001, 0004, 0005).
- Chapter 14: Frontier AI matched to its white paper. Changes: a compute trigger plus Algorithmic Capability Index tiers; verified containment; model-weight security; 15-day and 24-hour incident reporting with safe harbor; emergency suspension for hosted systems; independent evaluation and audits; a reasonableness liability standard; oversight at Commerce/NIST with a federal floor and one national reporting standard; an honest-limit note (decisions 0001, 0013). The Frontier AI System definition now matches the paper.
- Chapter 21: Social Security matched to its white paper. Changes: the payroll cap is eliminated; benefits are credited only up to the taxable maximum, which stays indexed to wages; no rate increase below the maximum; pass-through income is covered on the same basis as wages; endowment governance; retirement age kept at 67 with no new means test; no solvency claim until scored. The minimum-benefit increase is removed (decisions 0001, 0009, 0010).
- Website: the health, Social Security, AI, carbon and fiscal summaries now follow the v1.1 working draft. The document-status note and change log say so.

### Financing (P1)
- Chapter 22 rewritten as the Master Financing Framework: every revenue stream assigned to exactly one use, recurring programs funded only from stable revenue, a program funding map, Sovereign Wealth Reserve rules, a funded spending cap, a borrowing rule, no double counting, CBO/JCT costing, and combined tax-rate disclosure (decisions 0004–0008).
- Section 1.2: the spending cap can rise only with scored revenue (decision 0007).
- Section 1.3 and the Definitions: the Sovereign Wealth Reserve is for recession stabilization only and is funded by the wealth tax (decision 0004).
- Section 1.4 and throughout: the Millionaire Fair-Share Tax is renamed the Extreme Wealth Fair-Share Tax (decision 0015).
- Section 3.3: the Innovation Fund is financed by a fixed share of drug-negotiation savings (decision 0005).
- Chapter 15: carbon and methane fee revenue split 80 / 10 / 10; border tariff receipts go to the household dividend; the Transition Fund ends on a set date; the methane fee covers the largest manure lagoons, with livestock and family farms handled through voluntary incentives (decisions 0006, 0011).
- Section 21.4: the Social Security Endowment is funded only from payroll-reform revenue beyond scheduled benefits and reserves, not from the wealth tax (decisions 0001, 0004).

### Added
- Markdown master source: the published v1.0 platform split into one file per chapter (`platform/`), matching the published PDF word for word (decision 0018, 0020).
- The three white papers as markdown (`white-papers/`).
- Restored front matter: Author's Note (including the AI-assistance disclosure), Document Information, and Version History (decision 0020).
- Decision records 0001–0020 (`decisions/`).
- Data files: cited baselines with sources and dates, revenue-to-use assignments, costing table (`data/`).
- Templates, issue and pull-request templates, build script and release workflow.
- License: CC BY-ND 4.0 for text, CC BY 4.0 for data and tooling (decision 0019).

### Changed
- Copyright line in the front matter now names the license instead of "All rights reserved" (decision 0019).

### Not yet changed
- No policy text has changed. The website and published PDFs are unchanged.

## v1.0 (November 2026)
- First public release: Full Platform, Executive Summary, One-Pager, and white papers on Social Security, Universal Health Insurance, and Frontier AI Governance.
