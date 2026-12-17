# Water Quality & Microbial Risk Dashboard

[Live demo](https://roberthasitorus.github.io/water-risk-dashboard/)

An interactive dashboard for exploring water-quality measurements and estimated contamination risk. Pick a sample (or upload your own CSV) and see its risk score, which measurements push that score the most, and how samples compare with each other.

## Why I built this

During my internship at PT SUCOFINDO's microbiology lab, I ran 10-15 water samples a day. The slowest part was always waiting on microbial results, while the quick measurements (turbidity, conductivity, temperature, pH) were available right away. This dashboard is my attempt at the question that kept coming up for me: how much can those fast measurements tell you before the slow result comes back?

It's a single `index.html` with no backend and no build step, so anyone can open it and click around.

## What it does

- Six preset field samples to start with (shallow well, deep well, river intake, municipal tap, rainwater tank, post-flood surface water)
- CSV upload to swap in your own samples
- A low / moderate / high risk score for each sample
- A feature importance chart showing how much each measurement counts toward the score
- A scatter plot where you pick the x and y axes, colored by predicted risk
- A "Model notes" tab that explains how the score is built

## How the score works

Each sample's turbidity, conductivity, temperature, and pH are standardized against rough typical freshwater ranges, multiplied by a weight, added together, and passed through a sigmoid function to get a probability between 0 and 1.

| Input | Weight | Notes |
|---|---|---|
| Turbidity | 1.6 | Higher turbidity raises risk |
| Conductivity | 0.9 | Higher conductivity raises risk |
| Temperature | 0.7 | Warmer water raises risk |
| pH | 0.9 | Uses distance from neutral (7.0), so both acidic and alkaline water raise risk |

Risk labels: under 33% is low, 33% to 66% is moderate, and 66% or higher is high.

E. coli is shown next to each preset sample for comparison, but it is not an input. It's the slow result I'm trying to anticipate, so feeding it in would be circular.

## CSV format

```csv
name,ph,turbidity,conductivity,temperature,ecoli
Well A,6.4,9.2,610,27.5,38
River intake,7.6,14.8,480,29.2,64
```

`ph`, `turbidity`, `conductivity`, and `temperature` are required. `name` and `ecoli` are optional.

## Limitations

- **The weights are illustrative, not fitted.** I chose them to reflect the general direction of each relationship, not by training on data. The score is not connected to a trained model.
- The "typical freshwater ranges" used for standardizing are rough values I picked, not official standards.
- The six preset samples are made-up examples, not real lab results.
- This is a learning and exploration tool. It should never be used to decide whether water is safe to drink.

## What's next

My trained models live in a separate project, where I compared four classifiers on 3,276 water samples with scikit-learn: [water-quality-project](https://github.com/roberthasitorus/water-quality-project). The next step is replacing the hand-picked weights here with coefficients from a model I actually trained, so the dashboard reflects real results.

## Technologies

HTML, CSS, JavaScript, Chart.js, PapaParse

## Run it yourself

Open `index.html` in any browser. To host it for free, push this repo to GitHub, go to Settings → Pages, and deploy from the `main` branch.
