# FD Verification Report

Generated: `2026-12-15T22:00:06Z`

## Ranking policy

The published ranking is **highest callable resident-domestic-retail FD rate**, including callable special-tenure schemes (for example, 444/555-day products). Non-callable, bulk, NRI-only, and institutional products are excluded from the main ranking. Special products are retained separately in bank evidence.

## Public-sector audit

| Rank | Bank | Rate | Verification |
|---:|---|---:|---|
| 1 | Bank of Baroda | 6.95% | LIVE_VERIFIED |
| 2 | Canara Bank | 6.95% | LIVE_VERIFIED |
| 3 | Indian Overseas Bank | 6.95% | LIVE_VERIFIED |
| 4 | Punjab National Bank | 6.80% | LIVE_VERIFIED |
| 5 | Union Bank of India | 6.80% | LIVE_VERIFIED |

### Bank of India

- Status: **FAILED**
- Evidence source: `https://bankofindia.bank.in/interest-rate/rupee-term-deposit-rate`
- Rate: **not available**
- Rank: **not ranked** because no acceptable current official evidence was fetched.
- Reason: official BOI pages and the official policy-document candidate returned HTTP 403 to this automation runner; no current downloadable rate schedule was verified.

### State Bank of India

- Status: **not ranked**
- Rank: **not ranked**
- SBI is excluded from the Top 5 because its verified callable retail rate ranks not ranked, below the five highest verified public-sector rates.

## Changes since previous snapshot

| Bank | Old rate | Corrected rate | Old rank | New rank | Root cause |
|---|---:|---:|---:|---:|---|
| IDFC FIRST Bank | 7.25% | 7.5% | 2 | 1 | adapter/source-column correction |
| Axis Bank | 6.5% | 6.75% | 6 | 5 | adapter/source-column correction |
| Bank of Baroda | 6.85% | 6.95% | 3 | 1 | adapter/source-column correction |
| Canara Bank | 6.75% | 6.95% | 3 | 2 | adapter/source-column correction |
| Utkarsh Small Finance Bank | 8.0% | 8.1% | — | 3 | adapter/source-column correction |
| AU Small Finance Bank | 7.4% | 7.6% | 5 | 5 | adapter/source-column correction |
| Jana Small Finance Bank | 8.0% | 8.1% | 3 | 2 | adapter/source-column correction |
| Federal Bank | 6.9% | 7.15% | 5 | 4 | adapter/source-column correction |
| Union Bank of India | 6.55% | 6.8% | 4 | 5 | adapter/source-column correction |
| Ujjivan Small Finance Bank | 8.1% | 8.2% | 2 | 1 | adapter/source-column correction |
| RBL Bank | 7.0% | 7.4% | 4 | 3 | RBL adapter previously selected non-callable/Super Senior columns; corrected to callable General/Senior columns |
| Indian Overseas Bank | 6.75% | 6.95% | 4 | 3 | adapter/source-column correction |

## Evidence blocks for ranked banks

### private_sector
- **IDFC FIRST Bank** — table: `Interest Rates for Domestic / NRO / NRE Fixed Deposits of less than ₹3 Crore w.e.f. 12 th December 2026*`; tenure: `500 days – 2 years`; regular column: `General` = **7.50%**; senior column: `Senior Citizen` = **7.75%**; source: https://www.idfcfirst.bank.in/personal-banking/deposits/fixed-deposit/fd-interest-rates
- **Bandhan Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `2 years to less than 3 years`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **7.45%**; senior column: `Senior Citizen Interest Rates (per annum)` = **7.95%**; source: https://www.bandhan.bank.in/fixed-deposit
- **RBL Bank** — table: `Fixed Deposits – Less than INR 3 crores – Premature Withdrawal Allowed`; tenure: `18 months to 36 months`; regular column: `General Citizen — Interest Rates (per annum)` = **7.40%**; senior column: `Senior Citizen — Senior Citizen Interest Rates (per annum)` = **7.90%**; source: https://www.rbl.bank.in/interest-rates
- **Federal Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `18 months`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **7.15%**; senior column: `Senior Citizen Interest Rates (per annum)` = **7.75%**; source: https://www.federal.bank.in/deposit-rate
- **Axis Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `18 months < 2 years`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **6.75%**; senior column: `Senior Citizen Interest Rates (per annum)` = **7.50%**; source: https://www.axisbank.com/interest-rate-on-deposits
### public_sector
- **Bank of Baroda** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `bob Golden Goal deposit Scheme (555 Days)`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **6.95%**; senior column: `Senior Citizen Interest Rates (per annum)` = **7.45%**; source: https://bankofbaroda.bank.in/interest-rate-and-service-charges/deposits-interest-rates/fixed-deposits-callable-and-non-callable-upto-ten-crores
- **Canara Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `555 Days ##`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **6.95%**; senior column: `Senior Citizen Interest Rates (per annum)` = **7.45%**; source: https://www.canarabank.bank.in/term-deposits-rate-of-interest-p.a.
- **Indian Overseas Bank** — table: `Revised retail deposits below Rs. 3 Crore; callable counterpart to separately listed non-callable deposits`; tenure: `444 Days`; regular column: `Revised Rates for Deposits below Rs. 3 Crore W.E.F 10.12.2026 (in %)` = **6.95%**; senior column: `Senior Citizen additional interest: +0.50% over applicable retail rate` = **7.45%**; source: https://www.iob.bank.in/en/domestic-nro-nre-retail-term-deposit-rates
- **Punjab National Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `680 Days`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **6.80%**; senior column: `Senior Citizen Interest Rates (per annum)` = **7.30%**; source: https://www.pnbindia.in/interest-rates-deposit.html
- **Union Bank of India** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `555 Days`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **6.80%**; senior column: `Senior Citizen Interest Rates (per annum)` = **7.30%**; source: https://www.unionbankofindia.bank.in/en/details/rate-of-interest
### small_finance
- **Ujjivan Small Finance Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `3 Year 1 Day – 3 year 6 months`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **8.20%**; senior column: `Senior Citizen Interest Rates (per annum)` = **8.70%**; source: https://www.ujjivansfb.bank.in/interest-rates
- **Jana Small Finance Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `3 Years (1095 Days)`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **8.10%**; senior column: `Senior Citizen Interest Rates (per annum)` = **8.60%**; source: https://www.janabank.com/interest-rates/
- **Utkarsh Small Finance Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `666 Days`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **8.10%**; senior column: `Senior Citizen Interest Rates (per annum)` = **8.50%**; source: https://www.utkarsh.bank.in/personal/digital-products/digital-fixed-deposit
- **Shivalik Small Finance Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `23 months 1 day to 27 months`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **8.00%**; senior column: `Senior Citizen Interest Rates (per annum)` = **8.25%**; source: https://shivalik.bank.in/interest-rate
- **AU Small Finance Bank** — table: `Callable domestic resident retail FD table (adapter-selected)`; tenure: `24 Months 1 Day to 30 Months`; regular column: `General/Regular Citizen Interest Rates (per annum)` = **7.60%**; senior column: `Senior Citizen Interest Rates (per annum)` = **8.10%**; source: https://www.au.bank.in/interest-rates/fixed-deposit-interest-rates
