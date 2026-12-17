---
name: reporting-pack-digest
description: >-
  Turn a portfolio company's monthly or quarterly reporting pack into a short
  digest the deal team can act on: which columns were compared (stated up
  front), actuals against budget and prior year for the month and year to
  date, the variances that matter ranked by size, each explanation labeled as
  management's, visible in the pack, or unexplained, KPI trends across recent
  packs, covenant and liquidity headroom, and questions for management. Each
  company's KPIs, thresholds and pack location are saved in a one-time setup.
  For private equity and private credit deal teams, portfolio operations
  groups, and board directors. Trigger on "digest the monthly pack", "how did
  [company] do versus budget", a request to set up or change the skill's
  settings, or an uploaded reporting pack. Do NOT use to draft board minutes;
  use the board-minutes-drafter skill. Do NOT use for a public company's
  results; use the earnings-call-extractor skill. Not a valuation or an audit.
license: MIT
metadata:
  author: latourai
  version: '1.0'
---

# Reporting Pack Digest

The monthly pack lands as forty pages of statements and KPI tabs, and three people on the deal team each spend twenty minutes finding the same four things in it. This reads the pack once, says exactly which columns it compared, ranks what moved against budget and prior year, separates management's explanation from what the numbers themselves show, and saves a digest everyone works from. The partner gets the page; the associate gets the hour back.

## Why this skill exists

Reading a reporting pack is not hard, but it is easy to get quietly wrong. The classic failure is a confident summary built on the wrong comparison: month against year-to-date budget, actuals against a reforecast labeled "budget", or this year's adjusted EBITDA against last year's reported figure. Every sentence that follows is then well-written and false, and nobody notices because the conclusion sounds plausible. A digest that states its column mapping before it states anything else makes that error visible in ten seconds.

The second failure is the borrowed explanation. Management commentary says revenue missed "on timing". A summary that repeats this as fact has turned an assertion into a finding. The pack usually contains enough to test it: if the shortfall is timing, backlog or deferred revenue should be up and next month's forecast should absorb it. The useful digest keeps three things apart: what management said, what the pack itself shows, and what nobody has explained.

The third is repetition. When each team member runs their own read, the firm ends up with three slightly different versions of the month and no memory of last month's corrections. One saved digest, one file of extracted figures, and a running list of corrections means the fourth month's read is better than the first.

## Inputs

**Required:**
- The reporting pack for the period: PDF, Excel, or slides, with at least an income statement. It can be attached, or pulled from connected file storage if the user names the company and period. If that storage isn't connected, ask for the file.

**Optional but high-value:**
- Prior packs or prior digests for the same company, for trends and restatement checks
- The approved budget, if the pack does not carry budget columns
- The underwriting case or value-creation plan, to read the month against what the deal was bought on
- Covenant levels and definitions from the credit agreement
- Anything the team is watching this month (a customer, a plant, a pricing action)

**Set once in setup (step 0):** for each company, its fiscal calendar, the KPIs that matter with their definitions, the materiality threshold, covenant levels, where packs arrive and where digests are saved.

**Missing-input behavior:** The pack alone is enough for a digest. With no prior packs, skip the trend section and say so. With no budget columns and no budget supplied, compare to prior year only and state it at the top. With no covenant levels, report the leverage and coverage figures the pack shows and mark headroom as not assessed. If a page the digest needs is missing or unreadable (a scanned image, a locked sheet), name it under Gaps and carry on; never fill a figure from memory or from a prior period.

## How it works

### 0. First-run setup (once per company, then only when asked)

Run setup the first time the skill is used for a company, or when the user says "set up reporting-pack-digest" or "change my reporting-pack-digest settings". Look for a saved settings file first (`reporting-pack-digest-settings.md`, in the project's files or the company's reporting folder). If it has an entry for this company, read it and skip setup.

Setup is one short round of questions, each with a default the user can accept; "none" is a valid answer to any of them:

1. **Detect before asking.** Read the pack and any prior packs the user points to, and pre-fill the fiscal calendar, the reporting currency and units, and the KPIs the pack already tracks, for confirmation.
2. **Ask, in one message:**
   - **Fiscal calendar:** year-end month, and whether months are calendar or 4-4-5. Default: as detected from the pack.
   - **KPIs that matter:** the five to ten measures the team watches, with the definition the company uses for each. Default: the KPIs on the pack's summary page, definitions marked unconfirmed.
   - **Materiality:** the variance size below which a line is not discussed. Default: 5% of the line and 1% of the period's revenue, both exceeded.
   - **Covenants:** each tested ratio, its level, and its test dates. Default: none; headroom is then not assessed.
   - **Where packs arrive and where digests go:** a folder in SharePoint / OneDrive, Google Drive, Box or Dropbox. Default: the user attaches the pack and the digest is returned in the conversation.
3. **Save the settings** to `reporting-pack-digest-settings.md` in plain language the user can edit, one section per company. If nothing persistent can be written, show the settings as a short block and tell the user to paste it into their project instructions.
4. **Continue straight into the digest** if the user gave a pack with the setup request.

On every later run: read the settings and never re-ask. Setup never blocks a first run: if the user says "skip setup", use the defaults and say what was assumed.

### Steps for each pack

1. **Map the pack before reading it.** List the statements and schedules present and the period covered. For every table that will be used, identify each column by its own header: actual, budget, reforecast, prior year; month, quarter, year to date, last twelve months. Note the units and currency. Write this mapping down; it goes at the top of the digest. Where a header is ambiguous ("Plan", "FC2", an unlabeled column), do not guess: state the two readings, use the one the totals support, and flag it.
2. **Check that the pack ties to itself.** Subtotals foot. Year to date equals the prior year-to-date plus this month where a prior pack is available. The balance sheet balances. The change in cash on the balance sheet matches the cash flow statement. Reported EBITDA plus the listed adjustments equals adjusted EBITDA. A break is reported as a finding with both figures and their pages, and the affected lines are marked as unreliable in what follows.
3. **Compute the variances.** For each income statement line and each saved KPI: actual against budget and against prior year, for the period and year to date, in amount and percent. State whether each variance is favorable or unfavorable in words; a positive number on a cost line is not good news.
4. **Rank by what matters.** Apply the materiality threshold and order the surviving lines by their effect on EBITDA and cash, not by percentage. A 40% variance on a small line sits below a 4% variance on revenue.
5. **Attach an explanation to each ranked variance, and label its source.** Three labels only:
   - **Management says:** the commentary's explanation, quoted or closely paraphrased with its page.
   - **Pack shows:** what the pack's own data supports, such as volume against price where both are disclosed, a named customer or site in a schedule, or a one-off itemized in the adjustments.
   - **Unexplained:** nothing in the pack accounts for it.
   Where management's explanation can be tested against the pack, test it and say whether the data agrees. Never supply a cause from general knowledge of the industry.
6. **Read the trend.** From prior packs or prior digests, lay out each saved KPI across the trailing periods available. Flag streaks (three consecutive misses against budget), reversals, and the full-year budget still required from the remaining months against the run rate so far.
7. **Check cash and covenants.** Cash, revolver drawn and available, net debt, and the main working capital movements. Where covenant levels are saved, compute each ratio as the pack presents it, the headroom, and the EBITDA decline that would breach it. Say clearly that the covenant definition in the credit agreement may differ from the pack's figures.
8. **Look for what changed in the pack itself.** Prior-period figures restated since the last pack, a KPI redefined or dropped, new categories of EBITDA adjustment, a page that used to be there and is not. Changes to the measuring stick often matter more than the measurements.
9. **Read against the underwriting case** when one was provided: each value-creation assumption the month's figures bear on, and whether the year to date is ahead, on, or behind it.
10. **Write the questions for management.** Specific, answerable from their own records, and ordered by the size of the variance they concern. Every unexplained variance and every failed tie-out produces a question.
11. **Save the work.** Save the digest and a plain table of the extracted figures (line, column, value, page) where setup says, named by company and period. If the user corrects a figure, a definition or a column mapping, record the correction in the settings file so the next run starts from it. Saved files are new files; nothing in the reporting folder is edited or replaced.

## Output format

Length follows the substance: cover what the task needs and leave out filler sections, restated summaries, and boilerplate. The digest itself should fit on one to two pages; the extracted figures go in the separate file.

```
# [Company] — reporting pack digest — [period]
Pack: [file name, date received] | Units: [ ] | Fiscal year ends: [ ]
Columns compared: Actual = [header, page] | Budget = [header, page] | Prior year = [header, page]
Mapping flags: [ambiguous headers and the reading used, or "none"]

## The month in three sentences
[What happened, what drove it, what needs attention.]

## Scorecard
| Measure | Actual | Budget | Var | Prior year | Var | YTD vs budget |
|---|---|---|---|---|---|---|

## Variances that matter (ranked by EBITDA and cash effect)
1. **[Line]** — [amount, %, favorable/unfavorable] vs [budget / prior year]
   - Management says: "[explanation]" (p. [n])
   - Pack shows: [what the data supports, or whether it agrees with management]
   - [or] Unexplained.

## Trend
| KPI | [M-5] | [M-4] | [M-3] | [M-2] | [M-1] | [M] | Note |
|---|---|---|---|---|---|---|---|
Full-year budget requires [x] per month for the remaining [n] months; run rate so far is [y].

## Cash and covenants
Cash [ ] | Revolver drawn / available [ ] | Net debt [ ]
| Covenant | Level | As presented in pack | Headroom | EBITDA decline to breach |
|---|---|---|---|---|
[Definitions per the pack; confirm against the credit agreement.]

## What changed in the pack
[Restated priors, redefined KPIs, new adjustments, missing pages. Or "nothing noted."]

## Against the underwriting case
[Only when one was provided: assumption — YTD position — ahead / on / behind.]

## Tie-out
[Checks run and passed; any break with both figures and pages.]

## Questions for management
1. [specific question] — [variance or finding it concerns]

## Gaps
[Pages missing or unreadable, comparisons not possible, sections skipped and why.]
```

## Where pack reading goes wrong

- **The wrong column.** Month against year-to-date, budget against reforecast, last twelve months against the fiscal year. Headers get abbreviated and columns get hidden; the mapping line at the top of the digest exists for this.
- **A moving budget.** Many companies reforecast mid-year and keep calling it the budget. A variance against a number that was reset two months ago says little. Note which version is in the pack and when it was set.
- **Adjusted against reported.** Comparing this year's adjusted EBITDA to last year's reported figure manufactures growth. Compare like with like, and show the adjustments as their own lines.
- **Creeping add-backs.** A new category of adjustment each quarter is a trend in its own right. Track the count and the total, not only the adjusted result.
- **Sign conventions.** Some packs show unfavorable cost variances as negative, some as positive, some in brackets. Decide from the arithmetic, not the formatting, and say favorable or unfavorable in words.
- **Calendar effects.** A five-week month in a 4-4-5 calendar, fewer working days, an early holiday. Check before calling a move a change in the business.
- **Seasonality.** For a seasonal business the prior month is the wrong comparison and the prior year is the right one.
- **Phasing dressed as performance.** A cost line under budget because the spend moved to next month is not a saving. Year-to-date figures and the full-year forecast tell them apart.
- **Mix hiding inside the average.** Flat revenue can be a price increase offsetting a volume decline. Where the pack discloses both, split them.
- **Restated priors.** If last month's actual in this pack differs from last month's pack, something was restated. It belongs in the digest whether or not the commentary mentions it.

## Guardrails

- **Every figure comes from the pack, with its page.** No figure is carried from memory, estimated, or taken from a prior period to fill a hole. A missing number is listed under Gaps.
- **Never invent a cause.** An explanation is management's, visible in the pack, or absent. Industry knowledge can shape a question for management; it never becomes a stated reason.
- **State the comparison before the conclusion.** The column mapping is the first thing the reader sees, and any ambiguity in it is flagged there.
- **Show arithmetic the reader can check.** Variances, headroom and required run rates are computed from quoted figures; where a spreadsheet or code tool is available, compute with it instead of in prose.
- **Covenant figures are indicative.** Credit agreement definitions of EBITDA and debt usually differ from the pack's. The digest reports the pack's presentation and says so; the compliance certificate is the company's and the lender's document.
- **This is a read of management's own reporting.** It is not an audit, a quality-of-earnings review, a valuation mark, or investment advice, and it does not verify that the pack is right.
- **Saved files never overwrite.** The digest and the figures file are new files beside the pack. The pack and prior digests are not edited, moved or deleted. If the save location can't be reached, return both in the conversation and say which system was unavailable.
- **Confidentiality:** portfolio company financials are material non-public information for the company and often for its lenders. Assume a firm-approved AI environment and keep the output internal.

## Example prompts

> "Here's the October pack for [company]. Digest it: actuals against budget and prior year, what moved, and what I should ask the CFO on Thursday."

> "Set up reporting-pack-digest for [company]. Fiscal year ends in June, 4-4-5 calendar. We watch revenue, gross margin, EBITDA, backlog, headcount and days sales outstanding. Leverage covenant is 5.5x, tested quarterly. Packs land in the 'Monthly reporting' folder and digests should be saved beside them."

> "Attached are the last six monthly packs. Run the digest on the latest one and tell me whether the margin miss is new or has been building, and whether anything was restated along the way."

> "Management says the revenue shortfall is timing. Read the pack and tell me whether the numbers support that."

## Works well with

**hundred-day-plan-drafter** sets the KPI baseline and reporting cadence this skill then reads every month, and its value-creation assumptions are the underwriting case to read against. Take the covenant levels and definitions from **credit-agreement-covenant-extractor** so the headroom table uses the right tests. The digest is a natural input to **board-minutes-drafter** when the pack is presented at a board meeting, and its portfolio notes feed **lp-update-generator** at quarter end.
