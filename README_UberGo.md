# Subscription Cancellation A and B Testing Project (Uber One)

A few months ago I signed up for Uber One, which costs 9.99 dollars a month. When I tried to cancel it, the app only let me pause it for a month instead of fully cancelling it, and I ended up getting charged again the next month without realizing it. I had to sit down on my laptop and manually go find the real cancel option, which took a lot more effort than signing up ever did.

This project looks at three ideas for fixing this kind of problem, and checks if each fix would actually lead to better outcomes for users, using real statistics instead of just assuming.

## What this project does

1. **One click cancellation vs multi step cancellation.** Does a one click process lead to more people successfully cancelling compared to a long multi step process, similar to the current Uber One flow.
2. **Clean cancellation flow vs retention offers and guilt messages.** Does a clean, uninterrupted flow lead to more completed cancellations compared to a flow that keeps showing retention offers or guilt messages.
3. **Immediate confirmation vs no confirmation.** Does sending an immediate cancellation confirmation lead to fewer people getting charged again by accident, compared to sending no confirmation at all.

## A note on the data

There is no public dataset for this exact topic, since companies do not publish their internal cancellation flow experiments, especially ones tied to practices that regulators are actively investigating. So every test in this notebook uses simulated data. The rates used to build the simulated data are grounded in real numbers from FTC complaints and published subscription research, not random guesses. All sources are listed inside the notebook.

## Method

Every test uses a chi square test, since the outcome in each case is a yes or no answer, meaning did the person successfully cancel, or did they get charged again by accident. For each test I set up a clear hypothesis, defined the two groups, picked one metric to measure, ran the test, and wrote a plain recommendation at the end.

## Results

| Test | Groups compared | Result | Recommendation |
|------|------------------|--------|-----------------|
| Test 1 (simulated) | multi step cancel vs one click cancel | statistically significant | ship the change |
| Test 2 (simulated) | retention offers vs clean flow | statistically significant | ship the change |
| Test 3 (simulated) | no confirmation vs immediate confirmation | statistically significant | ship the change |

All three tests point in the same direction, making cancellation quick, clean, and clearly confirmed leads to much better outcomes for users.

## Real numbers this project is grounded in

1. FTC complaint against Uber Technologies, alleging Uber One cancellation can take up to 23 screens and 32 actions
2. Published research finding that 76 percent of subscription services use at least one dark pattern to obstruct cancellation
3. Published research finding that 42 percent of consumers report being charged for a subscription they believed they had already cancelled

## Tools used

Python, pandas, scipy, matplotlib, inside a Jupyter notebook.

## Files in this repo

- **Subscription_Cancellation_AB_Testing.ipynb** — the full notebook, with all the code, explanations, charts, and results
- **test1_chart.png, test2_chart.png, test3_chart.png** — saved charts from each test

## About me

I am a graduate student at Northeastern University's Khoury College of Computer Science. I built this project after personally running into this exact problem with my own Uber One subscription. I wanted to see if there was real data and research behind why this kind of cancellation flow causes so much trouble for users.

GitHub: [github.com/mohanaHarshita4](https://github.com/mohanaHarshita4)
LinkedIn: [linkedin.com/in/mohana-harshita](https://linkedin.com/in/mohana-harshita)
