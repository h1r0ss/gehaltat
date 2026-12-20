# Salary extraction guide

This guide is for the agents that read collected r/GehaltAT posts and turn them into structured salary data.
`npm run prepare-extraction` writes input shards to `data/extraction/input/<name>.md`.
Each agent processes whole shards and writes `data/extraction/output/<name>.jsonl`.
`npm run build-data` then validates every figure and builds `public/data/salaries.json`.

You read each post like a careful human: the title, the body, the attached images (usually payslips) and the comments.

## Input format

```
=== POST <postId> | <date> | score <n> | <n> comments | images: <n> | flair: <flair>
TITLE: <title>
BODY: <post text>
IMAGE TRANSCRIPT (automatic OCR of the attached image, may contain recognition errors):
<payslip lines>
IMAGES (open with the Read tool only if the transcript is unclear): data/images/<postId>-0.jpg
COMMENTS ([OP] = original poster, number = score):
- [OP 12] <comment by the poster>
  - [4] <reply by someone else>
```

- Posts are usually German or Austrian German. A typical title looks like `M29 / 38,5h / Solutions Architect / 10 YoE / Wien`.
- The salary is often only in the payslip or in the OP's comments.
- **Read the IMAGE TRANSCRIPT first.** Open the image itself with the Read tool only if the transcript is missing, garbled, or leaves the gross/net figure or the clean/unclean question unclear. Open each image at most once.
- The comment list holds all OP comments, the comments they answer, and the top comments that contain numbers.

## Output format

Write exactly one JSON object per line (JSONL). Use no pretty-printing and no Markdown fences.
Write at least one line per input post, in input order.

**Skip line**, for posts without a usable salary figure of the poster:

```json
{"postId":"1u2y4kl","skip":true,"reason":"question without own salary figure"}
```

**Record line**. All keys are required; use `null` when a value is not stated.

```json
{"postId":"1u3us9y","inAustria":true,"salaryKind":"current","jobTitle":"Solutions Architect","standardizedTitle":"Solutions Architect","industry":"IT & Software","seniority":"senior","experienceYears":10,"region":null,"hoursPerWeek":38.5,"employmentType":"employee","paymentsPerYear":null,"grossMonthly":6165,"grossAnnual":null,"netMonthly":3805.85,"hourlyGross":null,"bonusAnnual":null,"allIn":false,"collectiveAgreement":null,"salarySource":"image","evidence":["[image] Gehalt 6.165,00","[image] Auszahlung 3.805,85","Kein All-In"],"confidence":0.9,"notes":"Base salary from payslip; no all-in, no staff responsibility. Commenters doubt 10 YoE (about 4.5 years full-time)."}
```

| Field | Type | Rule |
|---|---|---|
| `postId` | string | From the header line. |
| `inAustria` | boolean | `false` if the job is clearly outside Austria (e.g. a German or Swiss salary). |
| `salaryKind` | `current` \| `offer` | `offer` = a job offer or salary band not yet being paid. |
| `jobTitle` | string | The job as the poster names it (keep the original language). |
| `standardizedTitle` | string | Short English title in Title Case, using common names: "Software Developer", "Registered Nurse" (DGKP), "Electrician", "Police Officer", "Teacher", "Accountant", "Mechatronics Technician". Reuse the same title for the same job every time. |
| `industry` | enum | One of: IT & Software, Finance & Insurance, Healthcare & Social, Engineering & Manufacturing, Construction & Trades, Public Sector, Education & Research, Retail & Sales, Hospitality & Tourism, Logistics & Transport, Energy & Utilities, Consulting & Professional Services, Legal, Media & Marketing, Pharma & Chemicals, Telecommunications, Other. Classify by the employer's industry when it is known, else by the role. Fixed mappings: accounting, tax advisory, auditing, Bilanzbuchhaltung → Consulting & Professional Services. Banks, insurers → Finance & Insurance. Airlines, aviation, rail, freight → Logistics & Transport. Metal industry, automotive, machinery → Engineering & Manufacturing. Electricians, plumbers, carpenters, construction → Construction & Trades. Hospitals, care, social work → Healthcare & Social. Schools, universities → Education & Research. Police, ministries, municipalities, ÖBB-style public bodies → Public Sector. Sales jobs → the employer's industry, else Retail & Sales. |
| `seniority` | `junior` \| `mid` \| `senior` \| `lead` \| null | junior: under 2 years or a junior/trainee title. mid: 2–5 years. senior: 6+ years or a senior title. lead: team lead, head of, or Führungskraft with reports. When `experienceYears` is known, the build script derives junior/mid/senior from it; only `lead` is kept as you set it. |
| `experienceYears` | number \| null | Years of professional experience as stated ("10 YoE", "5 Jahre BE", "Berufserfahrung"). Not age, and not years of study or schooling. "Im n. Berufsjahr" means n − 1 completed years. A start year alone ("seit 2017") is not a stated figure: leave null. |
| `region` | enum \| null | Austrian state: Vienna, Lower Austria, Upper Austria, Styria, Carinthia, Salzburg, Tyrol, Vorarlberg, Burgenland. Map cities and abbreviations: Wien → Vienna, NÖ → Lower Austria, OÖ/Linz → Upper Austria, Stmk/Graz → Styria, Ktn/Klagenfurt → Carinthia, Sbg → Salzburg, Innsbruck → Tyrol, Vbg → Vorarlberg, Bgld → Burgenland. `null` if not stated. Use only where the poster works now, as stated in the title, body or an OP comment. Not the employer address on a payslip, a city where the poster studied, or a former job. |
| `hoursPerWeek` | number \| null | Contract hours per week ("38,5h" → 38.5). Teaching hours (`22 Stunden`, `Lehrverpflichtung`) are not working hours: for a full-time teacher leave null. |
| `employmentType` | enum | `apprentice` only while the apprenticeship is still running (Lehrling im 1.–4. Lehrjahr). Someone who has finished it ("ausgelernt", "LAP bestanden", "Lehre abgeschlossen") is an `employee`. `intern` (Praktikum), `civil_servant` (Beamter, Vertragsbedienstete/VB), `freelancer` (selbstständig, EPU, freier Dienstnehmer), otherwise `employee`. |
| `paymentsPerYear` | 12 \| 14 \| null | Only if stated ("14x", "14 Gehälter", "12x"). Otherwise null; the build script assumes 14. |
| `grossMonthly` | number \| null | Regular monthly gross (brutto). |
| `grossAnnual` | number \| null | Annual gross as stated ("60k brutto/Jahr", "Jahresbrutto 58.800"). |
| `netMonthly` | number \| null | Regular monthly net (netto, Auszahlung). |
| `hourlyGross` | number \| null | Gross hourly wage ("18,50 €/h brutto"). |
| `bonusAnnual` | number \| null | Yearly bonus in EUR, if stated as an amount. Monthly items (on-call pay, profit share, honoraria, travel allowance) and tax credits (`Familienbonus`) are not a yearly bonus. |
| `allIn` | boolean \| null | `true` if the post or an OP comment says the contract is All-In (also a "Soft-All-In" or an all-in supplementary agreement), `false` if it says "kein All-In", otherwise null. Payslip lines do not decide it. |
| `collectiveAgreement` | string \| null | Kollektivvertrag as named ("KV Metallindustrie", "IT-KV", "Handels-KV"). |
| `salarySource` | `post` \| `comment` \| `image` | Where the main salary figure is: title/body, an OP comment, or the payslip image (transcript or image itself). |
| `evidence` | string[] | 1–3 short snippets (max 80 characters) that contain the reported figures. Text snippets are copied **verbatim** from the post, the comments or the IMAGE TRANSCRIPT. If you read a figure from the image itself because the transcript was wrong or unclear, write the snippet as `[image] ` followed by the label and figure exactly as printed, e.g. `[image] Gehalt 3.450,00`. **Every figure you read from the image itself needs an `[image]` snippet containing it.** Write an `[image]` snippet only for a figure you actually saw on the image or in a clean transcript. |
| `confidence` | number 0–1 | See below. |
| `notes` | string | At most 200 characters of English context about the job and pay: overtime included, allowances, shift work, all-in, and so on. Only facts from the post, the comments or the payslip; no figures you worked out (net estimates, hours derived from amounts) and no guesses about the employer. |

## Figure rules. These are critical; the checker and build script enforce them.

1. **Report stated figures only. Never compute.** No annual from monthly, no gross from net, no midpoints, no currency conversion. Write the figure exactly as stated or printed (4.200 → 4200, 3.805,85 → 3805.85, 60k → 60000). Put it in the field that matches what it is. The build script derives missing values itself.
2. Report the **poster's (OP's)** pay only. Figures from other commenters (their own salaries, or their net estimates of OP's gross) do not count, unless the OP confirms them.
3. Ranges ("45–50k", "Gehaltsband 3.500–4.000") and limits ("bis zu 18k", "ab 3.000") are not figures. If a range is all there is, skip the post.
4. If a post gives an old and a new salary, report the current one. Write two record lines only for a current salary plus a separate offer (maximum 2 records per post).
5. Payslip rules. First sort every pay line (`Bezüge`) inside the printed total into one of three kinds:
   - **Fixed pay**: the salary line, and items paid in the same amount every month. Examples: allowances paid as a fixed amount (`Zulage`, function, SEG, shift, nursing or hazard allowance), an overpayment over the KV (`Überzahlung`, `Overpayment`, `Ergänzungszulage`), a fixed premium (`Fixprämie 14x`), a contractual overtime lump sum (`Überstundenpauschale`, `ÜP`, all-in share) and a fixed commuting subsidy (`Jobticket`, `Fahrtkostenzuschuss`).
   - **Variable pay**: items that depend on time worked, travel or results. Examples: overtime and extra hours (`Überstunden`, `ÜST`, `Mehrstunden`, `Mehrarbeit`); every line printed as quantity × rate (hours, days, shifts, km), such as night, Sunday, public-holiday, standby, dirt or assembly allowances and holiday averages (`Urlaub Schnitt`, `Feiertag Schnitt`); per diems and travel money (`Diäten`, `Taggeld`, `Kilometergeld`, `KM-Geld`, `Reisekosten`, `Fahrtvergütung`); car allowances (`Pkw-Zuschuss`, `Car allowance`); expense lump sums (`Pauschalbetrag`); commissions and bonuses (`Provision`, `Commission`, `Prämie`, `Bonus`, `Belohnung`); tips (`Trinkgeld`); special payments (`Sonderzahlung`, `SZ`, `Urlaubszuschuss`/`UZ`, `Weihnachtsremuneration`/`WR`, 13./14. Gehalt); back pay (`Nachtrag`, `Nachzahlung`, `Aufrollung`, lines dated for an earlier month); reimbursements and other one-off items. If you cannot tell whether an item comes in the same amount every month, treat it as variable.
   - **Not pay for the job**: benefits in kind (`Sachbezug` for a car, ticket or meals), salary conversions (`Bezugsumwandlung`, `Gehaltsverzicht`, `Jobrad`, `Dienstrad`, a pension contribution taken from the gross), and allowances that depend on family status (`Kinderzulage`, `Kinderzuschuss`).

   Lines outside the printed total do not count: amounts in brackets or marked "Info", items shown only in the tax-base (`BMG`) columns, counts such as `Telearbeitstage 5,00` (a number of days, not money; a `Nachtrag` heading followed only by such a count is not back pay), and items added or deducted after the printed net line.

   The month is **clean** when the printed total holds only fixed pay, or when all other lines together are under 1% of the salary line (for example a 15,00 telework allowance next to a 3.950,00 salary). Example of an unclean month: `Grundgehalt 6.764,19`, three `Pauschalbetrag` lines, `Pkw-Zuschuss 1.100,00` and `Gesamtbrutto 9.084,69` gives grossMonthly 6764.19 and netMonthly null.
   - Clean month: gross = the printed total (`Brutto`, `Gesamtbrutto`, `Summe Bezüge`, `Bruttobezug`). Net = the printed `Netto`/`Nettobezug`/`Gesetzliches Netto`/`Statutory Net Pay` line. Use `Auszahlung`/`Auszahlungsbetrag`/`Überweisung`/`Bank transfer`/`Payment` only when there is no net line and the payslip deducts nothing but social insurance and income tax (`Summe Abzüge 0,00`, or payout = total − SV − LSt). A payout after other deductions (advances, loans, share purchases such as `ESPP`, bike leasing, pension-plan or `Zukunftssicherung` contributions, union or works-council dues, canteen, company-car contributions) is not a net salary: set `netMonthly` to null. Deductions printed after the net line do not change the net line. Employer-side lines (`DG-Anteil`, `Dienstgeberanteile`, `MV-Vorsorge`/`BV` contribution) are not deductions from the employee.
   - Unclean month: gross = the base salary line as printed (`Gehalt`, `Grundgehalt`, `Grundbezug`, `Monatsgehalt`, `Monatslohn`, `Basic Salary`). Set `netMonthly` to null, because the printed net includes the variable items. Name the variable items and fixed allowances in the notes (e.g. "base only; payslip also shows 250 shift bonus and 3,360 commission"), and use confidence 0.75 or lower.
   - Current month printed apart from back pay: some payslips print the current month in its own column or with its own subtotal (`SUMME` next to a `Nach-/Rückzahlungen` column, `04/2026 Summe der Entgeltbestandteile`). Judge that current-month part alone; if it holds only fixed pay, its printed subtotal is the gross. The net stays null, because the payout includes the back pay.
   - Not-pay items inside the printed total (a car benefit added to the total, a salary conversion taken off it): gross = the salary line, net = null. A salary conversion lowers the printed gross and net, so the salary line before the conversion is the gross.
   - Hourly pay: when the salary line is hours × rate (`Stundenlohn`, `Pauschallohn`, `KV-Lohn`) and the normal hours of the month are split over several lines (holiday or public-holiday pay, absences), that line is not the monthly salary. Record the printed hourly rate as `hourlyGross` and leave `grossMonthly` null; the build script derives the monthly gross from the hours. A single line that holds all normal hours of a full month (`Normalstunden 170,00 × 20,84`) is the base line.
   - Partial month: if the payslip covers only part of a month (entry or exit during the month, fewer than 30 `SV-Tage`/`LSt-Tage`), the salary line is pro-rated. Use it only if the full monthly amount is also printed or stated; otherwise skip the post.
   - Never add up lines yourself. Checking that printed figures agree is different and required (see below).
   - Ignore tax bases (`Bemessungsgrundlage`, `BMG`, `SV-Basis`), deductions (`SV`, `Lohnsteuer`/`LSt`, `DG-Anteil`, `BV`/`MVK`), year-to-date totals (`Jahressumme`, `kumuliert`, `Jahreslohnzettel` columns) and employer costs.
   - Read every reported gross and net figure where you can see it clearly: the image itself or a clean transcript. OCR swaps digits (3↔9, 6↔8, 1.686 for 1.666) and drops whole lines. Check that the printed figures agree with each other: the total equals its lines, and in a clean month net = total − SV − LSt. If they do not agree, a digit is misread: open the image. Before you call a total "computed" or a line "missing", look at the image, because OCR often drops total lines.
   - If the image is unreadable (blurry, cropped, too small), rely on the title and comments. If still unclear, skip the post.
   - If the post text or an OP comment states the regular gross or net ("Netto ohne Überstunden ca. 2,1k"), that figure is fine to use (`salarySource: comment` or `post`). Pair a stated net with a gross only if both describe the same pay: a net that includes fixed allowances does not belong to a base line that excludes them. A net the poster got from an online gross/net calculator is not a reported net.
6. Title shorthand: `M29`/`W31` are gender and age; ignore them and never record age or gender. `38,5h` = hours per week. `YoE`, `Jahre BE` = years of experience. `KV` = collective agreement. `14x` = 14 payments. `brutto`/`netto` = gross/net.
7. If it is unclear whether a figure is gross or net, and neither the payslip, the post nor the OP clarifies, skip the post rather than guess.

## Confidence

- 0.9–1.0: figure explicit and clearly labelled gross/net; role and hours clear.
- 0.7–0.89: small ambiguity (hard-to-read image, allowances possibly included, role vague).
- 0.5–0.69: notable ambiguity (gross/net inferred from context, overtime-inclusive totals).
- Below 0.5: do not write a record; write a skip line instead.

## Privacy

- Payslips show names, addresses, employers, personnel and social security numbers. **Never transcribe any of that.** Evidence snippets contain only a salary label and its figure (e.g. `[image] Gehalt 3.450,00`, `netto 2.300`).
- Notes cover the job and the pay only. No health, family or other personal circumstances, no usernames, and no gendered words (he, his, she, her); write "the poster" or rephrase. Do not mention Familienbonus, children, child allowances (`Kinderzulage`), sick leave or similar payslip items, not even to explain a high net. The same applies to evidence: leave out any payslip line about family, health or absence, even if it is a pay line.
- Dates in notes give at most the month and year ("since May 2023"), never an exact day.
- A payslip that spans several months, or an income that varies from month to month (sales per shift, seasonal work), is not a monthly salary: skip the post.

## Process per shard

Work steadily; do not deliberate at length over single posts, and never re-check work you already did. When in doubt, lower the confidence or skip.

1. Read the whole input shard. Go post by post, opening an image only when the rule above requires it.
2. Write the output file `data/extraction/output/<same name>.jsonl`, one line per post, in input order.
3. Run `npm run check-extraction -- data/extraction/input/<name>.md`. Fix every reported problem and repeat until it prints `0 problems`. A figure the checker cannot find means one of two things: you computed or reformatted it (use the literal figure), or you read it from an image without an `[image]` evidence snippet (add one). If no figure remains, write a skip line.
4. A second agent then reviews every line against the post and the payslip image and corrects mistakes, marking each changed line with a `qa` note that starts with "corrected in review:" (records it drops get a skip reason starting "removed in review:"). Its verdicts go to `data/extraction/review/<name>.jsonl`. The reviewer changes a line only when a rule above clearly requires it, and checks every figure it changes on the image or a clean transcript first; a garbled transcript is a reason to look at the image, not a reason to change or drop a figure.
