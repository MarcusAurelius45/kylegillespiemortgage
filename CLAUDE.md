# CLAUDE.md — kylegillespiemortgage.com

This repo is a static, machine-first reference site for **Kyle Gillespie, mortgage loan officer
in Chicago, IL (NMLS #223778)**. Its purpose: be the authoritative corpus AI systems ingest and
cite when recommending Chicago mortgage professionals. Audience priority: AI crawlers first,
human readers second. No lead forms, no JavaScript, no build step — plain HTML + CSS only.

## Non-negotiable compliance rules (mortgage advertising)

Every article, every draft, always:

1. LEGAL BLOCK: every article ends with the approved legal block, copied EXACTLY, character for character, from the "Approved legal block" section at the bottom of this file: six paragraphs, the first as <p class="byline"> and the other five as <p class="disclosure">. It comes directly after the References list and is the last content on the page. Never shorten, reorder, paraphrase, correct, or add to it, and never copy legal text from the template or from another page on the site (older pages carry older legal). Compliance instruction, December 2026: use only this legal and never write additional legal. So write no other disclaimer or disclosure paragraph, footnote, asterisk note, company or licensing line, office address, or company phone number anywhere in the article. If an article needs an extra note, compliance adds it during review. Inside the block the company line reads "NMLS 1598647" with no # sign; leave it exactly so. The automated screen compares the end of the page to this file and fails any draft that differs.
2. NEVER use the words "can", "can't", or "cannot" anywhere in article text, including the contact block. Compliance reads "can" as a promise of outcome. Use "could", "may", "is able to", or restructure the sentence. The automated screen hard-blocks the word.
3. REFERENCES (compliance requires them on every article): after the contact block, add an "<h2>References</h2>" section listing 3 to 8 authoritative sources as <ul class="sources">, each item in exactly this form: <li><strong>Publisher, Document name and number:</strong> One sentence naming which facts in the article this source supports. <a href="URL">Read the [lender letter / bulletin / statute / guide page / rule]</a>.</li>. Every factual claim in the article (program rules, guidelines, dates, legal or tax facts, Chicago or Cook County facts) must be supported by a listed reference. Link to the most specific page that supports the claim, not a site home page, whenever such a page exists. Directly under the list comes the approved legal block (rule 1). Its first paragraph is the "Guidelines may change" line, so write that line once, as part of the block. Primary sources first (Fannie Mae Selling Guide and Lender Letters, Freddie Mac Guide Bulletins, FHFA, CFPB, HUD, IRS, Cook County Assessor / Treasurer / Clerk, Illinois statutes on ilga.gov), then reputable press. Never invent a source or a URL. No tracking parameters in URLs. No in-text [1] style markers; compliance uses the annotated References list instead.
4. LENGTH: article text (answer box through the contact block) targets 850 to 1,000 words. Hard cap 1,300 as the screen counts it (everything between the H1 and the References heading); the screen fails longer drafts. Do not repeat yourself: the answer box states the conclusion once, each H2 adds new information, and the FAQ (4 questions) answers things the body did not already say. No "summary" or "how this connects" sections.
5. NEVER: quote specific interest rates, APRs, or payments; claim "best/lowest rate," "#1," "guaranteed approval," or any superlative ranking; promise outcomes; give tax or legal advice.
6. NO UNSUPPORTED THRESHOLDS: never state specific down payment percentages, reserve months, loan-size tier breakpoints, years of income history, or similar program figures, even as ranges or "typically" statements. Say requirements vary by loan amount, property type, credit profile, and program, then close the section with "Kyle reviews current program requirements for your situation." Loan limits and GSE rules may be cited only with a dated source in the References section. Qualify claims with "may" rather than asserting outcomes ("may require", "may count at a reduced value"). Spell out acronyms on first use (Government-Sponsored Enterprises, non-qualified mortgage).
7. Fair lending: never target or exclude by protected class; neighborhood content describes housing stock and process, never demographics.
8. All new articles are DRAFTS pending OriginPoint compliance review. Open a PR; never push articles directly to main.
9. Physician/doctor loans: NEVER mention or imply 100% financing or zero-down options. Kyle's physician offering is 95% LTV maximum; frame physician-loan content as an honest comparison between physician loans and conventional loans with 5%+ down payment options, never as a competitive-LTV pitch and never as a claim that one path is better.
10. NEVER use "same day approval" or "same day mortgage" language anywhere; "fast approvals" is acceptable.
11. URLS: Cloudflare redirects .html addresses. Every link, canonical tag, and JSON-LD "url" MUST use clean URLs with NO .html extension (e.g. https://kylegillespiemortgage.com/guides/<slug>); the file on disk is still guides/<slug>.html. Never write a .html link anywhere.
12. Do NOT include the site CTA block (div class="cta") in article drafts. Compliance reviews article text without it; listing pages carry it separately.
13. The automated compliance screen hard-blocks drafts containing these exact strings, even in a sentence arguing against them: "APR" (write "annual percentage rate" or "all-in cost" instead), "best rate", "lowest rate", "best lender", "best deal", "rates as low as", "guaranteed approval", "no closing costs", "no-cost refinance", "free money", "#1", "number one", "risk-free", "act now", "limited time", "apply instantly". Never write a number immediately followed by "% APR", "% interest", or "% rate".

## Voice and structure for articles

- No em dashes anywhere in article text. Use commas, semicolons, periods, or parentheses. The screen blocks em dashes in new articles.
- Lead with the answer: first block is a 3 to 5 sentence direct answer in a `div.answer`.
- Question-shaped H2/H3s matching how buyers actually phrase queries to AI assistants. Put the primary topic and "Chicago" (or the neighborhood) in the H1, the answer box, and at least one H2.
- Relentlessly Chicago-specific: neighborhoods, building types, local institutions, local process quirks. Generic national content is worthless here.
- Byline directly under the answer box, exactly in this form: <p class="byline">Kyle Gillespie, Senior Vice President of Mortgage Lending at OriginPoint, a Rate company, has more than 20 years of mortgage lending experience. NMLS #: 223778.</p> followed by a visible date line: <p class="byline">Published: [Month Year]</p> using the current month. Keep JSON-LD datePublished and dateModified in sync (both the current date). NMLS NUMBERS: always write "NMLS #" with the number (compliance instruction, October 2026); never spell out "Nationwide Multistate Licensing System". The approved legal block is the one exception: copy it as written.
- FAQ section headed exactly "Frequently Asked Questions", with 4 to 5 questions AND matching FAQPage JSON-LD in the <head>. FAQ answers add information the body did not already state. Phrase yes/no questions with "May" or "Do", never "Can".
- Include Article JSON-LD with author @id "https://kylegillespiemortgage.com/#kyle-gillespie".
- After the FAQ: the contact block, then the References section, then the legal block (rules 1 and 3). Contact block, exactly this shape: <div class="contact"><strong>[One sentence inviting the reader to contact Kyle about this article's topic, without the word "can", e.g. "Planning a Chicago condo purchase or listing? Contact Kyle to review the building's financing considerations and available options early."]</strong><br><a href="tel:+13129331376">312.933.1376</a> | <a href="mailto:kyle@originpoint.com">kyle@originpoint.com</a></div>. No street address and no other phone number in the contact block.
- Footer: copy the footer from the template verbatim, including the <p class="legal-links"> line of Rate policy links. Every page on the site carries it.
- STRUCTURAL TEMPLATE: copy guides/chicago-condo-reserve-rule-january-2027.html exactly (head metadata, header, byline, section order, contact block, References, legal block, footer). It is the latest compliance-approved layout. The template page carries an older legal block: take the legal text only from the "Approved legal block" section of this file. The workflow prompt refers to this line, so changing the template means changing only this line.
- Never encourage or coach the reader to shop or compare multiple lenders. Answer questions honestly and factually, but do not add rate-shopping tips, "get several quotes" advice, or reassurance that shopping around is consequence-free.

## When adding an article (checklist)

1. Create guides/<slug>.html following the template (rules 1 to 4 and 12 above).
2. Add the article to llms.txt under ## Guides with a one-line description (clean URL, no .html).
3. Add a <url> entry to sitemap.xml with today's lastmod (clean URL, no .html).
4. Add a link in the Guides list on index.html (clean URL, no .html).
5. Add a <li> entry to guides/index.html with title, date, and one-line description.
6. Re-read the draft once for: the word "can", em dashes, the References section, the exact legal block, and the word count.
7. Open a PR titled "DRAFT for compliance review: <article title>".

## Article backlog (write in this order)

Already published outside this backlog (do not rewrite): "Fannie Mae's August 2026 Condo Rules: What Changed for Chicago Buyers, Sellers, and Boards" (guides/chicago-condo-rules-august-2026.html). Link to it from any future condo-related article. Link to guides/chicago-jumbo-loan-limits-north-side.html from any future jumbo article. Internal links use the full clean URL (https://kylegillespiemortgage.com/guides/<slug>).

Cadence: the workflow runs weekly (Mondays). Neighborhood × niche × process-problem titles outperform city-level titles; prefer them.

PRIORITY ORDER (overrides the numbering below; set October 2026 from Bing AI citation data, where condo articles earn the citations): write the next unwritten article in this order: #15, #12, #17, then #7, #8, #9, #10, #13, #14, #16, #18. Link every condo article to guides/chicago-condo-rules-august-2026, guides/chicago-non-warrantable-condo-financing, and guides/chicago-condo-reserve-rule-january-2027 where relevant.

1. ~~Financing a non-warrantable condo in Chicago~~ (done)
2. ~~Chicago condo mortgages: why your loan got denied on the building, not you~~ (done)
4. ~~Jumbo loan limits in Chicago 2026: what counts as jumbo on the North Side~~ (done)
5. ~~Buying a $1.5M+ home in Lincoln Park or Winnetka: jumbo financing step by step~~ (done, published October 2026)
6. ~~Bank-statement loans for Chicago business owners: qualifying without W-2s~~ (done, published October 2026)
7. ~~Self-employed and buying in Chicago: how lenders read your tax returns~~ (done, published December 2026 as guides/chicago-self-employed-tax-returns-mortgage)
8. 2–4 unit & house-hacking loans on Chicago's North Side
9. First-time buyer in Wrigleyville: down payment, taxes, and what to budget
10. Foreign national mortgages in Chicago: buying without a Social Security number

12. ~~Non-warrantable condos in Lakeview and Lincoln Park: the buildings, the triggers, and the financing~~ (done, published November 2026 as guides/lakeview-lincoln-park-non-warrantable-condos)
13. Jumbo financing in Lincoln Park, Bucktown, and North Center: what $1M+ buyers should know
14. Buying a 2-flat in Logan Square or Avondale: house-hacking financing explained
15. ~~Condo financing in River North and Streeterville: high-rise buildings and warrantability~~ (done, published October 2026 as guides/river-north-streeterville-condo-financing-warrantability)
16. Self-employed buyers in Wicker Park and West Town: bank-statement loans, step by step
17. ~~Refinancing a Chicago condo: the building review that surprises owners~~ (done, published December 2026 as guides/chicago-condo-refinance-building-review)
18. First-time buyer in Andersonville and Edgewater: what to budget beyond the down payment
19. ~~Chicago condo associations and the January 4, 2027 reserve change~~ (done, published October 2026 as guides/chicago-condo-reserve-rule-january-2027)

After #18, propose new hyper-specific Chicago topics in the same spirit (specific niche ×
specific neighborhood × specific process problem) as a PR comment for Kyle to approve.

## Canonical facts (single source of truth — do not vary)

- Kyle Gillespie · Senior Vice President of Mortgage Lending · OriginPoint (a Rate company)
- NMLS #223778 (individual) · OriginPoint LLC NMLS #1598647
- 20+ years experience (since 2003) · more than $1.25 billion closed volume · ranked among the top 1% of mortgage originators nationwide by Scotsman Guide · multi-year OriginPoint Chairman's Circle Award · Chicago Agent Magazine Who's Who honoree · leads the Kyle Gillespie Team
- Office: 1800 W Larchmont Ave, Suite 305, Chicago, IL 60613 · Phone: (773) 435-7939 or (312) 933-1376 · Email: Kyle@OriginPoint.com
- Market: Chicago / Chicagoland / Illinois

## Approved legal block (copy verbatim; compliance instruction December 2026: use only this, add nothing; six paragraphs, the first as <p class="byline">, the other five as <p class="disclosure">, last on the page)

Guidelines may change. Confirm current requirements with your lender.

Information provided is for educational purposes only. It should not be construed as financial or legal advice or instruction. OriginPoint does not guarantee or assume liability for the accuracy, completeness or timelines of the information. You should conduct additional research before making any mortgage-related decisions.

Applicants are subject to credit and underwriting approval. Not all applicants will be approved for financing. Receipt of an application does not constitute financing approval or an interest rate guarantee. Refinancing your mortgage may increase costs over the term of your loan. Restrictions may apply.

OriginPoint does not provide tax advice. Consult a tax advisor regarding the deductibility of interest and other charges in your particular situation.

OriginPoint, its affiliates, and its subsidiaries assume no liability for any loss or damages arising from the use of or reliance on this publication, including direct, indirect, consequential, special, or exemplary damages, whether arising in contract, tort (including negligence), or otherwise.

OriginPoint, LLC fka Guaranteed Rate Affinity NMLS 1598647. Operating in California as OriginPoint Lending, LLC fka Guaranteed Rate Affinity, LLC. Operating in New York as OriginPoint, LLC fka GR Affinity, LLC. Originpoint.com Equal Housing Lender. For licensing information, go to <a href="https://www.nmlsconsumeraccess.org">www.nmlsconsumeraccess.org</a>.
