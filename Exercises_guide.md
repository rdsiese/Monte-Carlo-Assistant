# Practice exercises: write your own prompts

To get started, attach the file `MC_Assistant.md` to the chat (nothing else is needed). Then paste this first prompt:

```
Follow the instructions in the attached file MC_Assistant.md for this whole conversation.
```

If you paste the text of an exercise, the assistant will not solve it: it will ask you which are the Assumptions and their distributions, which are the Forecasts and how many scenarios to run (you don't need to give the formulas; it takes them from the text). The assistant will ask you to describe your problem. Unlike the cases, there are no ready-made prompts: **you** build the model. Tell the assistant:

1. **Assumptions** (uncertain inputs) and their distributions, e.g. `Price is Uniform(18, 23)`, `Demand is Triangular(1000, 4000, 5000)`.
2. **Fixed inputs** with their values (and which ones are decision variables you may change).
3. **How the Forecast is calculated** from the inputs (a formula in words or symbols). Conditions are fine: `if there is a recession, ...`.
4. **Number of scenarios** (10,000 if you don't say).
5. **What you want to see**: statistics and chart, a probability, a confidence interval, etc.

## Example (Question 1)

```
Assumptions: Price ~ Uniform(18, 23) euros/ton. Maintenance ~ Triangular(1, 3, 4) euros/ton.
Fixed: Tons = 150,000; Raw materials = 10 per ton; Operating cost = 2.5 per ton.
Forecast: Gross profit = (Price - Raw materials - Operating cost - Maintenance) x Tons.
Run 10,000 scenarios.
```

Then ask follow-up questions, for example:

- `What is the probability that Gross profit is above 800,000?`
- `Show the percentiles.`
- `Add a recession: it happens with probability 30%. If it happens, Price is Uniform(15, 20); otherwise Uniform(18, 23). Run the simulation.`
- `What is the 95% confidence interval of the mean?`

## Tips

- **Repeated inputs.** Say it explicitly: `the return of each of the 30 years is an independent Normal(12%, 2%)`, or `for each of the 100 homes, independently, ...`. The assistant draws a separate value for each one. If you want the same value in all years, say so.
- **A variable number of years.** `Years is Discrete Uniform(3, 10); the cash flow is received in years 1 to Years.`
- **Something that happens only sometimes.** `The drug is approved if the number of subjects who pass (Binomial(100, 0.25)) is at least 20; the advertising cost is incurred only if it is approved.`
- **Decision variables.** Mark them (`Payment = 3,000 is a decision variable`). You can then say `Set Payment to 4,000 and run`, or `Run for Payment = 4,000, 4,500 and 5,000`, and ask for the mean or for a percentile at each value, e.g. `Show the 10th percentile for Payment = 4,000 and 4,100`. To find the amount that reaches a target, try values and compare.
- **Compare numbers of scenarios.** `Run the simulation with 10,000 and with 50,000 scenarios.`
- Results change slightly from run to run: that is normal.
- If the assistant misunderstood something, correct it in one sentence; it will update the model.
- The assistant does not interpret results unless you ask (`Explain the shape of the chart`).
