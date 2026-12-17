# Water Quality & Microbial Risk Dashboard

An interactive, browser-based dashboard for exploring water-quality measurements and estimated contamination risk. Pick a sample (or upload your own CSV) and see its risk score, which measurements drive the score, and how samples relate to each other.

No build step and no backend: it's a single `index.html` using [Chart.js](https://www.chartjs.org/) and [PapaParse](https://www.papaparse.com/) from a CDN.

## Features

- **Sample picker** with 6 preset field samples (wells, river, tap, rainwater, post-flood surface water)
- **CSV upload** with columns `ph, turbidity, conductivity, temperature, ecoli` (`ecoli` and `name` are optional)
- **Risk score** (low / moderate / high) estimated from turbidity, conductivity, temperature, and pH
- **Feature importance** chart
- **Explore relationships** scatter plot with selectable axes, colored by predicted risk
- **Model notes** tab explaining how the score is built

## Run it locally

Open `index.html` in a browser. That's it.

## Host it free on GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save
4. After a minute or so the site is live at `https://<your-username>.github.io/<repo-name>/`

## How the score works

The risk score is a logistic-style function of four standardized inputs (turbidity, conductivity, temperature, pH deviation from neutral) with fixed, illustrative weights. **It is not connected to a trained model.** E. coli counts are displayed for comparison but intentionally not used as an input.

For the trained models and cross-validated results, see the companion project: [water-quality-project](https://github.com/YOUR-USERNAME/water-quality-project) (Python / scikit-learn, 3,276 samples).

## CSV format

```csv
name,ph,turbidity,conductivity,temperature,ecoli
Well A,6.4,9.2,610,27.5,38
River intake,7.6,14.8,480,29.2,64
```
