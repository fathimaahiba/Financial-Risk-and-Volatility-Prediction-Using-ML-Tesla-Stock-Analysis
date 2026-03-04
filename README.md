# Financial-Risk-and-Volatility-Prediction-Using-ML-Tesla-Stock-Analysis


Project Overview

This project explores the predictability of stock market behavior using machine learning on historical Tesla stock data. The goal is not simply to predict price direction, but to investigate how different market behaviors—such as large price movements and volatility regimes—can be modeled using engineered financial features.

Through a series of experiments, the project demonstrates that while short-term price direction is largely unpredictable, certain market conditions such as high volatility and large market moves exhibit stronger structural patterns that machine learning models can capture.

Objectives

The main objectives of this project were:

Analyze historical Tesla stock behavior using exploratory data analysis.

Engineer meaningful financial features from price and volume data.

Evaluate machine learning models for predicting different market outcomes.

Investigate the limits of daily price direction prediction.

Reframe prediction tasks toward market risk and event detection.

Data Source

Historical Tesla stock data was collected using the Yahoo Finance API, covering more than a decade of daily market activity.

The dataset includes:

Open price

High price

Low price

Close price

Trading volume

Feature Engineering

Several time-series features were engineered to capture market behavior:

Moving Averages (MA20, MA50) to represent short and medium-term trends

Rolling Volatility (20-day) to capture market risk and instability

Momentum Indicators (5-day and 10-day) to measure price acceleration

Volume-Based Features including rolling volume averages and volume ratios

These features provide signals related to trend, momentum, and market participation.

Experiments Conducted

Three different prediction tasks were explored to understand what aspects of the market are predictable.

1. Daily Direction Prediction

The first experiment attempted to predict whether the stock price would move up or down the next day.

Result:
Accuracy remained close to 50%, indicating that daily price direction is largely noise-driven and consistent with market efficiency theory.

2. Large Price Movement Detection

The second experiment reframed the task to predict whether the market would experience an unusually large move the following day.

A large move was defined as returns exceeding the 75th percentile of historical absolute returns.

Result:
The model achieved approximately 58% accuracy, suggesting that extreme market events contain partially predictable structure.

3. High Volatility Prediction

The final experiment focused on predicting high volatility periods, defined as days where rolling volatility exceeds the upper quartile of its historical distribution.

Result:
The model achieved approximately 95% accuracy, reflecting the well-known phenomenon of volatility clustering in financial markets.

Key Findings
Prediction Task	Accuracy	Insight
Daily Direction	~50%	Short-term direction behaves close to random
Large Move Detection	~58%	Extreme market events show partial predictability
High Volatility Prediction	~95%	Volatility exhibits strong temporal persistence

These results highlight that machine learning is more effective for modeling market risk and regime changes than for predicting daily price direction.

Models Used

The following machine learning models were evaluated:

Random Forest Classifier

Gradient Boosting Classifier

Time-aware train-test splitting was used to ensure realistic evaluation and avoid data leakage.

Lessons Learned

This project provided several key insights:

Short-term stock direction prediction is inherently noisy.

Proper target definition is critical in financial machine learning.

Event detection and risk modeling are more suitable ML tasks than direct price prediction.

Avoiding data leakage is essential for realistic model performance.
