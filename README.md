# NT project calculator (skaiciuokle)

A browser-based calculator for comparing 2 to 4 real-estate development scenarios side by side. It totals project costs, applies VAT, models construction timelines and net rental income, estimates residual value, and calculates Yield on Cost, payback, WACC-discounted NPV and effective annual IRR.

**Live app:** https://investnt.vercel.app

The interface is in Lithuanian (`Projekto sąnaudų ir pajamų skaičiuoklė`). The calculator runs entirely in the browser from a single `index.html` file with no external dependencies, installation, or backend required.

## What it calculates

Each scenario column has editable names and independent inputs and outputs, with a summary bar at the top highlighting the strongest NPV and IRR across options.

### Cost build-up
- Land price and land area
- Building area
- Design work, construction work, project management, construction supervision, expert reviews, architect supervision, site landscaping/roads, and completion/registration
- Contingency reserve (%)
- Derived totals: construction cost, design and management cost, total project cost excluding VAT, and project cost per m² excluding VAT

### VAT
- A VAT rate (default 21%) applied to the total project cost, with VAT amount and the final price including VAT shown separately

### Timeline, rental income and operating assumptions
- Construction duration (in months) — land is paid at month 0, construction and management costs are spread evenly across the construction period, and rent starts after completion
- Monthly gross rent (with gross rent per m² calculated automatically)
- Vacancy rate (%) and operating expenses / OPEX (% of collected rent)
- Derived net operating income: monthly NOI and annual NOI
- Rental / holding period (in months)
- Residual (terminal) value at the end of the holding period via Exit Cap Rate (%) — enter `0` to exclude residual value
- Discount rate (WACC, effective annual %)

### Investment metrics
- **Yield on Cost** — annual NOI divided by pre-VAT project cost
- **Payback period** — years to recover pre-VAT investment, including construction time
- **Total net return** — undiscounted cumulative net rent plus residual value minus pre-VAT investment
- **NPV** — present value of monthly cash flows discounted at the effective monthly rate implied by WACC
- **IRR** — effective annual internal rate of return across the full construction and holding cash-flow schedule

## Sharing and export
- Add, duplicate, rename, or remove scenarios (2–4 options at once)
- **Copy link** — encodes all current scenarios in the URL hash to share an exact comparison with partners or investors
- **Export CSV** and **Print / PDF** — save or print the full comparison table
- **Reset** — restore the default example

## How to use
1. Open https://investnt.vercel.app.
2. Enter or adjust the inputs for Variant A and Variant B, or add/duplicate up to 4 variants.
3. Totals, NOI, Yield on Cost, payback, NPV and IRR update automatically as you type.
4. Use the top summary bar to compare how changes in area, construction cost, timeline, rent, or exit cap rate affect each option.

*Note: Calculations are based on pre-VAT project costs and exclude debt financing (interest/LTV) and income or property taxes. Default figures in the form are illustrative starting values only, not a recommended project.*
