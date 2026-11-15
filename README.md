# NT project calculator (skaiciuokle)

A browser-based calculator for comparing two real-estate development scenarios side by side. It totals project costs, applies VAT, models rental income, and calculates WACC-discounted NPV and IRR.

**Live app:** [https://investnt.vercel.app](https://investnt.vercel.app)

The interface is in Lithuanian (`Projekto sąnaudų ir pajamų skaičiuoklė`). The calculator runs entirely in the browser from a single `index.html` file — no installation or backend is required.

## What it calculates

Each of the two scenario columns has the same inputs and outputs.

**Cost build-up**

- Land price and land area
- Building area
- Design work, construction work, project management, construction supervision, expert reviews, architect supervision, site landscaping/roads, and completion/registration
- Derived totals: construction cost, design and management cost, and total project cost excluding VAT

**VAT**

- A VAT rate (default 21%) applied to the total project cost, with VAT amount and the final price including VAT shown separately

**Rental income and investment metrics**

- Monthly rent and rental period (in months)
- Discount rate (WACC)
- **NPV** — present value of the monthly rental cash flows minus the pre-VAT total project cost, discounted at WACC / 12
- **IRR** — the annualised internal rate of return implied by the same pre-VAT investment and monthly rent over the rental period

Values in either scenario column can be changed independently, so two cost or rent assumptions can be compared directly.

## How to use

1. Open [https://investnt.vercel.app](https://investnt.vercel.app).
2. Enter or adjust the inputs for Scenario 1 and Scenario 2 (land, areas, unit costs, VAT rate, monthly rent, rental period and WACC).
3. Totals, VAT, NPV and IRR update automatically as you type.
4. Compare the two columns to see how a change in cost, rent or discount rate affects project value.

Default figures in the form are illustrative starting values only, not a recommended project.
