# 🏎️ F1 Pit Crew Analytics: Automated Anomaly Detection

## 👋 The Pitch

In Formula 1, a race is often won or lost in the pit lane. A standard pit lane transit takes about 23 to 25 seconds. If a mechanic struggles with a wheel gun or the car drops off the jack, that time spikes.

Instead of manually guessing what counts as a "slow" pit stop, I built an Unsupervised Machine Learning pipeline using an **Isolation Forest** to mathematically detect and flag anomalous pit stops across the first 5 races of the 2023 season.

## 🛠️ The Tech Stack

- **Algorithm:** `Isolation Forest` (Unsupervised Anomaly Detection)
- **Data Processing:** `pandas`, `numpy`
- **Visualization:** `seaborn`, `matplotlib`
- **API:** `FastF1` (Telemetry data)

## 🧗‍♂️ The Engineering Challenges

1. **The Ergast Database Shutdown:** The community standard API for exact pit-box stationary times (Ergast) was recently deprecated. I had to engineer a workaround by extracting a driver's `PitInTime` on one lap and subtracting it from their `PitOutTime` on the subsequent lap using pure telemetry data to calculate total pit lane duration.
2. **Unsupervised Outlier Detection:** Pit stop times are heavily skewed. Rather than hard-coding an arbitrary threshold (e.g., "anything over 30s is bad"), I trained an Isolation Forest with a 5% contamination factor to dynamically calculate the threshold separating normal variance from catastrophic mechanical/human errors.
3. **Robust Statistics:** When building the Pit Crew Leaderboard, using a standard `.mean()` was impossible because a single 60-second botched stop would ruin a crew's average. I implemented `.median()` aggregations to capture the crew's true baseline speed, pairing it with an `Error_Rate_%` metric to measure consistency.

## 📊 What the Data Revealed

- **The Threshold:** The Isolation Forest mathematically drew the line for a "botched" stop right around the **[Insert the Anomaly Threshold from your chart]** second mark.
- **Crew Consistency:** By grouping the anomalies, I was able to build a leaderboard proving that raw speed doesn't matter if the crew has a high error rate. The top crews combine a low median transit time with zero flags from the anomaly detector.

## 🚀 How to Run Locally

1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the Jupyter Notebook.
   _(Note: A `.gitignore` is included to prevent the massive FastF1 cache from pushing to version control. The first execution will take a moment to download the telemetry for 5 full races)._
