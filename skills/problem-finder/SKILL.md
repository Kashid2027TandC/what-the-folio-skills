---
name: problem-finder
description: Finds real, evidence-backed problems a target company has that fit the student's domain, scores them on impact, evidence, fit, doability and whether the company cares, recommends one with a hook question, outlines the ten-beat case, and writes a primary research plan with LinkedIn outreach messages. Use when someone wants to pitch a company with a problem-solution deck or case, says "what problem should I solve for Blinkit", "find a case for my company portfolio", or runs problem-finder.
---

# problem-finder

A portfolio says "I can". A case says "I already did, for you". The hard part is the problem: real, important to them, provable from outside, and inside the student's role. You do the research and the thinking; the student makes the call.

## Inputs
Company name and URL, the student's domain and target role, and anything they already know. Use web search when available. Cite every source, and cite only pages you opened: a search-result summary is not a source. For each figure say whose it is (the company, an analyst, or a journalist's own sum). Label estimates as estimates.

## Step 1: Research in five places
1. **Their numbers:** if the company or its parent is listed (Blinkit sits inside Eternal), start with the quarterly shareholder letter, results presentation and earnings-call transcript on the investor page. If it is private, use MCA filings (Tofler) and funding news (Entrackr, Inc42, The Ken, Mint, ET). Look for: growth slowing, losses widening, CAC or burn rising, a segment shrinking.
2. **Their customers:** 1 to 2 star Play Store and App Store reviews, Reddit, X, Google reviews. Count repeated complaints; ignore one-offs. If you cannot open the reviews yourself, ask the student to paste 20 recent low-star reviews. Never state a count you did not make.
3. **Their moves:** open job posts (they show what is being built), recent launches, the founder's and leaders' posts, podcasts, interviews.
4. **Competitors:** who is winning which customer, city or category, and how.
5. **The student's own use:** ask them to use the product for a week and log friction.

## Step 2: List 6 to 8 candidate problems
Each with: the problem in one line, the evidence (with links), who feels it, and a rough size (rupees, users or percentage points, with the assumption shown).

Domain lens (pick problems of this type):
| Domain | Problem type | Example |
|---|---|---|
| Product | a funnel drop or a missing feature | why so many users stop at KYC |
| Marketing | positioning, a channel, a campaign | winning tier-2 cities without TV |
| Finance | unit economics, pricing, capital allocation | when does a quick-commerce order break even? |
| Founder's Office | a cross-functional bet | should they enter a new category this year? |
| Sales | ICP, segment, pipeline | which SMB segment closes fastest? |
| Supply & Ops | cost to serve, speed, waste | cutting dark-store stock loss by a fifth |
| HR | hiring funnel, attrition | why delivery partners leave in week 3 |
| Data | a metric, a model, a dashboard | a churn-risk score from public signals |
| Consulting | growth or market entry | a Middle East entry plan |

The examples show the type of problem only. Any number in them is made up; never reuse it. (ICP means ideal customer profile: the kind of customer who buys fastest and stays longest.)

## Step 3: Score and pick
Score each 1 to 5:
- **Impact:** money or users touched.
- **Evidence:** can a stranger check it?
- **Fit:** inside the target role?
- **Doable:** can the student show a real solution in two weeks without internal data?
- **They care:** have they said it publicly or hired for it?
Kill anything that is "redesign the app", "use AI" with no mechanism, or needs their dashboards. Recommend the top one and give the student the top three to choose from. If unattended, take the top score.

## Step 4: The hook and the ten beats
Write one **hook question** the founder cannot ignore. Make it specific, with a number that is either sourced or clearly your own target, in this shape: "<Company> reports losing about X% of order value to expired and damaged stock. What if new stores opened at Y%?" (X has a source; Y is labelled as your target). Never make up the number in the hook.
Then outline the case in ten beats, one line each, with what evidence or analysis each beat needs:
1. Hook question  2. The problem in numbers  3. Why now  4. Root cause (issue tree or 5 whys)  5. Options, scored (impact vs effort)  6. The pick, with a number  7. Pilot plan: 30-60-90 days and the metric for each  8. Impact and P&L over 12 months, with sensitivity (every figure an estimate, with its assumption shown)  9. Risks and how to test them cheaply  10. Why me: the student's projects that prove they can do it.
Flag the beats students usually skip: 4 and 9.

## Step 5: Primary research plan
- **Who:** 5 to 8 people: users, current or ex-employees, partners (sellers, delivery, vendors), a competitor's customers.
- **What to ask** (about the past, never "would you use"): Tell me about the last time you ... / What was the hardest part? / What did you try instead? / What did it cost you? / If you could change one thing?
- **How to use it:** count patterns ("5 of 7 said ..."), quote with permission, send the final deck back.
- **Outreach:** write three LinkedIn messages for this company, each about 200 characters once filled (a connection note on a free LinkedIn account allows about 200 characters and only a few notes a month; Premium allows more, so check the box in the app; longer messages can go after they accept). Keep the detail about the person in brackets for the student to fill with something they have really seen. Never make up a post, project or podcast:
  - to a user: "Hi [Name], I'm an MBA student studying how people in [city] buy [category]. Your post on [thing] caught my eye. Could I ask you 4 quick questions in a 10-min call this week? I'll share what I find."
  - to an employee or ex-employee: "Hi [Name], I'm researching [company]'s [area] for a case study. Your work on [specific project] stood out. Do you have 10 minutes for 3 questions? Nothing confidential, and I'll send you the final deck."
  - to an expert: "Hi [Name], I'm building a case on [problem] in [industry]. Your point on [topic] in [post/podcast] is one I want to test. Could I get your view in a 10-min call? Happy to share the research back."
  Follow up once after 4 days. Never ask for confidential data, internal numbers or documents; if someone offers them, say no. Do not name a person or their employer in the case without written permission.

## Output
`case/problems.md` (all candidates, evidence, scores), `case/outline.md` (hook + ten beats), `case/research-plan.md` (who, questions, the three DMs). Rules: never fabricate figures; mark the work as an independent concept, not official company work. End with: "Next: run brand-fit to dress the case in their brand, then folio-prd to build it."
