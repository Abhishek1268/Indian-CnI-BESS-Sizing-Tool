# Indian C&I BESS Sizing Tool

A Python tool that checks whether a battery makes financial sense at an Indian industrial site, and which contract structure makes it work.

## The problem

Factories in India pay a large part of their electricity bill for their peak demand, not only for the energy they use.

For example, a factory peaks at 500 kW for 15 minutes in May. The utility bills that peak for the whole month. If the factory crosses its contract limit, it also pays a penalty.

A battery (BESS) can help in three ways:

- It absorbs the peak, so the bill is based on a lower number.
- It keeps the factory under its contract limit.
- It charges at night when electricity is cheap and discharges in the expensive hours.

This tool estimates whether that is worth the cost.

## The business model I tested

Battery as a service (BaaS): an energy company installs and owns the battery, the factory pays nothing upfront, and the two share the savings. It works like rooftop solar leasing.

## Case study

| Detail | Value |
|---|---|
| Customer | [example customer name or description] |
| Location | Hyderabad, Telangana |
| Electricity provider | TSSPDCL |
| Contract limit | 500 kVA |
| Problem | Exceeds the limit in 9 of 12 months and pays penalties |

**Data note:** the load profile is synthetic

## What the tool does

1. Reads 12 months of load data recorded every 15 minutes (35,136 data points).
2. Finds the months where demand goes over the contract limit, and by how much.
3. Sizes the battery in kW and kWh, using chemistry, efficiency and degradation.
4. Calculates three savings streams:

| Saving | What it means | Year 1 |
|---|---|---|
| Demand charge reduction | A lower peak gives a lower monthly demand bill | INR 6.21 lakh |
| Penalty saving | No contract breaches, so no penalties | INR 2.02 lakh |
| Time of day arbitrage | Charge at night, use during the expensive hours | INR 5.83 lakh |
| Total | | INR 14.06 lakh |

5. Compares two contract structures: revenue share and a fixed monthly fee.
6. Runs a 15 year financial model with degradation, tariff escalation, loan repayment and a discount rate. It gives NPV, ROI and payback.
7. Writes a 4 sheet Excel report with charts.

## Results

Battery: LFP, 110 kW, 300 kWh, total cost INR 93.8 lakh.

**Revenue share (the company takes 80% of savings)**

- The customer saves INR 2.81 lakh in year 1 with no investment.
- Company NPV is INR +1.58 lakh, payback in year 12.
- ROI on equity is 425% [explain how this is calculated, or remove it].
- The NPV is small compared with the INR 93.8 lakh cost, so this deal is only just viable.

**Fixed monthly fee**

- The most the customer can afford is INR 82,000 a month.
- The least the company needs to break even is INR 1,13,000 a month.
- The gap is INR 31,000 a month, so it is not viable.

In this case, revenue share works and a fixed fee does not.

## How I got to a viable deal

The first version of the model gave a negative NPV. I changed one assumption at a time until the numbers worked:

| Change | NPV after the change |
|---|---|
| Starting point | INR -95 lakh |
| Corrected the financing structure | INR -42 lakh |
| Changed the tariff category [say why this is correct for the customer] | INR -29 lakh |
| Lowered the battery cost | INR -17 lakh |
| Lengthened the contract | INR -11 lakh |
| Raised the revenue share | INR -10.5 lakh |
| Added a second arbitrage cycle | INR +1.58 lakh |

This shows how sensitive the result is. The deal only works with these assumptions together, and a change to any of them can turn the NPV negative.

## The Excel report

| Sheet | What it shows |
|---|---|
| Executive Summary | One page with the key numbers and the load profile chart |
| Cash Flow Model | Cash flows by year and the payback curve |
| Monthly Savings | How savings change between summer and winter |
| Battery and Tariff | Battery degradation over 15 years and the tariff structure |

## How to run it

You need Python 3.8 or above and Jupyter Notebook.

    pip install pandas numpy matplotlib openpyxl
    git clone https://github.com/Abhishek1268/Indian-CnI-BESS-Sizing-Tool
    cd Indian-CnI-BESS-Sizing-Tool
    jupyter notebook BESS_Sizing_Tool.ipynb

Run all cells from top to bottom. The notebook creates the sample load profile itself, so you do not need a data file to start.

To use your own data, replace the data generation cell with:

    df = pd.read_csv('your_file.csv', parse_dates=['timestamp'])

The file needs two columns: `timestamp` (every 15 minutes) and `demand_kw`.

## Changing the inputs for another customer

The main inputs are at the top of each block:

    SANCTIONED_LIMIT_KW          = 450    # from the customer's DISCOM contract
    PEAK_SHAVING_TARGET_PCT      = 20     # how much of the peak to shave
    MD_CHARGE_INR_PER_KVA_MONTH  = 500    # from the local tariff schedule
    BATTERY_COST_INR_PER_KWH     = 25000  # current market price
    COMPANY_REVENUE_SHARE_PCT    = 80     # contract negotiation
    CONTRACT_YEARS               = 15     # contract length

Change these and the whole model recalculates.

## Files

- `BESS_Sizing_Tool.ipynb`: the main notebook
- `load_profile_xyz_12m.csv`: sample 12 month load data
- `BESS_BaaS_Report_xyz.xlsx`: sample Excel output
- `chart_load.png`, `chart_monthly.png`, `chart_payback.png`, `chart_degradation.png`: charts

## Tech stack

Python, Pandas, NumPy, Matplotlib, OpenPyXL, Jupyter Notebook.

## Tariff source

The tariff numbers come from the TSSPDCL tariff schedule for FY 2025-26. Check the current schedule before reusing them.

- Demand charge: INR 500 per kVA per month
- Energy charge: INR 7.65 per kWh
- Peak surcharge: INR 1.00 per kWh (6 to 10 am and 6 to 10 pm)
- Off-peak rebate: INR 1.50 per kWh (10 pm to 6 am)
- Billing demand: the higher of the actual peak or 80% of contracted demand

## Limits

- This is one example customer, so the results do not apply to other sites.
- Data: synthetic
- Degradation, tariff escalation and loan terms are assumptions, listed in the notebook.

---
## Project Visuals

### Load Profile — Peak Shaving Effect
![Load Profile](chart_load.png)

### Monthly Savings Breakdown
![Monthly Savings](chart_monthly.png)

### Company Payback Curve
![Payback Curve](chart_payback.png)

### Battery Degradation Over 15 Years
![Battery Degradation](chart_degradation.png)

---

## About the Author

**Abhishekkumar Prakashkumar Panchal**

M.Eng. Smart Energy Systems | Hochschule Ansbach, Germany

I build techno-economic models for battery storage and 
energy management systems with a focus on the Indian 
and European C&I markets.

[LinkedIn](https://www.linkedin.com/in/abhishekkumar-prakashkumar-panchal) 
| [GitHub](https://github.com/Abhishek1268)
| abhishekpanchal3041@gmail.com

---

## Licence

MIT - free to use with attribution.
