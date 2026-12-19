# Validation report — Slovakia Legal Entities (RPO snapshot 2026-12-05 + daily deltas to 2026-12-19)

## Scope
- Source: Register právnických osôb (RPO), Slovakia, official bulk export
  (monthly init_2026-12-05, 23 parts, plus daily delta files 2026-12-06 to
  2026-12-19), CC BY 4.0 (ŠÚ SR / Ministerstvo vnútra SR).
- Kept: 658,636 legal entities (507,621 active, 151,015 terminated).
- Excluded by legal form: natural-person / sole-trader forms
  (codes 000/001/005/100-110/422/995; forms 005 and 995 were measured to
  contain natural-person names). Person columns (statutory bodies,
  shareholders, authorisations), street addresses and DIČ tax numbers are
  not included.
- This is a registry dataset. It contains NO financial statements,
  turnover, employees, contact details, e-mail addresses or phone numbers.

## Reconciliation
- Init records read: 2,299,358; excluded at init:
  1,641,595. Daily-delta records read:
  36,809; excluded: 20,278;
  overrides applied: 15,658; new entities:
  873.
- Active + terminated = 507,621 + 151,015 = 658,636.
- rpo_id is unique on all rows. Unique IČO values: 655,195;
  IČO missing on 1,926 rows where the source states none.
  IČO is therefore not a complete key; rpo_id is.
- s.r.o. (limited liability) active: 387,345; a.s. (joint-stock)
  active: 6,671. Registered capital in EUR on
  478,433 rows, median EUR 5,000
  (registered capital, not paid-in capital or assets).

## QA gates (19/19 PASS, data/qa-result.md)
Row count vs build stats; rpo_id uniqueness; no excluded natural-person
forms; no person/street columns; IČO missing only where source states none
(<=2,000); IČO 8-9 digits where present; English legal form on every row;
active flag consistent with terminated; established/terminated dates parse;
terminated >= established except <=10 source anomalies; capital numeric
where present and currency present iff capital present; NACE 4-digit where
present; postal code 5-digit where present except <=3,000 foreign/legacy
values; municipality and name on every row; init+daily accounting;
active+terminated = rows.

## Fill rates (full population)
- rpo_id: 658,636 (100.00%)
- ico: 656,710 (99.71%)
- name: 658,636 (100.00%)
- legal_form_code: 658,636 (100.00%)
- legal_form_sk: 658,636 (100.00%)
- legal_form_en: 658,636 (100.00%)
- established: 658,636 (100.00%)
- terminated: 151,015 (22.93%)
- active: 658,636 (100.00%)
- legal_status_sk: 164,431 (24.97%)
- municipality: 658,636 (100.00%)
- municipality_code: 555,184 (84.29%)
- postal_code: 642,057 (97.48%)
- country_code: 658,636 (100.00%)
- source_register_sk: 658,636 (100.00%)
- registration_office: 658,636 (100.00%)
- registration_number: 658,636 (100.00%)
- nace_code: 511,810 (77.71%)
- nace_sk: 511,810 (77.71%)
- esa2010_code: 557,182 (84.60%)
- registered_capital: 532,793 (80.89%)
- registered_capital_currency: 532,793 (80.89%)
- contains_inconsistency: 658,636 (100.00%)

## Known anomalies and limits (disclosed, not cleaned away)
- Establishment dates include source anomalies: 177 rows dated before
  1900 (earliest 0001-01-03, including 133 rows in 1800) and 508 rows in
  1900-1949. These are as published; filter established >= 1950-01-01 if
  you need a clean founding-date series.
- Municipality values are as published: Bratislava and Košice city parts
  (mestská časť) appear as separate municipality values alongside plain
  "Bratislava" (32,126 active rows). City totals require aggregating
  the parts yourself; the top-municipality list in the product copy is by
  published value, not by city.
- NACE activity names (nace_sk) and source-register / legal-status values
  are Slovak as published. English is provided for legal form, the data
  dictionary, this report and the README — not for every categorical value.
- country_code is the source numeric code (703 on 658,293 rows); a small
  number of foreign-seat entities carry other codes.
- contains_inconsistency is the source's own data-quality flag, kept as-is.
- Snapshot, not a live feed: changes after 2026-12-19 are not reflected
  until an update edition.
