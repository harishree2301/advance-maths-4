

📊 Spread Locator: Statistical Distribution Analysis Model 🚀

📘 Project Summary

This project focuses on analyzing e-commerce transaction data using various probability distributions and statistical techniques in Python 🐍📊. The dataset includes information such as transaction amount 💰, transaction count 🔢, region 🌍, transaction date 📅, and transaction status ✅❌. The goal of the project is to understand how transactions behave, identify the statistical distributions that best fit the data, and generate meaningful insights that can help businesses make smarter, data-driven decisions 📈.

By exploring transaction patterns and customer spending behavior, the project demonstrates how statistical methods can be used to uncover valuable information hidden within large datasets.

🛠️ Tools & Technologies Used

The following tools and libraries were used throughout the analysis:

🐍 Python Programming
📒 Jupyter Notebook
📊 Pandas for data cleaning and analysis
🔢 NumPy for mathematical and numerical operations
📈 Matplotlib for creating charts and visualizations
📘 SciPy for probability distributions and statistical calculations
📉 Statsmodels for Q-Q Plot analysis and distribution evaluation
📊 Statistical Concepts Applied

To better understand the data, several important statistical concepts were applied:

🎯 Bernoulli Distribution – Used to analyze transaction status, where each transaction can either be successful or unsuccessful.
🎲 Binomial Distribution – Used to estimate the probability of a certain number of successful transactions within a fixed number of attempts.
📈 Poisson Distribution – Used to study how frequently transactions occur during a specific time period.
📊 Log-Normal Distribution – Applied to transaction amounts, as spending data is often unevenly distributed and positively skewed.
📉 Power Law Distribution – Used to examine whether a small number of transactions contribute a large share of total revenue.
📋 Q-Q Plot Analysis – Used to compare the dataset with a theoretical normal distribution and assess data normality.
🔄 Box-Cox Transformation – Applied to reduce skewness and improve the distribution of the data.
📏 Z-Score Analysis – Used to identify unusually high-value transactions and potential outliers.
📈 Probability Density Function (PDF) – Used to visualize how transaction amounts are distributed.
📉 Cumulative Distribution Function (CDF) – Used to understand cumulative probabilities across transaction values.
🎯 Key Findings

✅ Transaction status was effectively represented using the Bernoulli Distribution, as each transaction has only two possible outcomes.

✅ Transaction frequency was successfully analyzed using Binomial and Poisson Distributions, helping to understand how often transactions occur.

✅ Transaction amounts showed a clear positive skew, making the Log-Normal Distribution the most suitable model for customer spending behavior.

✅ Power Law analysis suggested that a small number of high-value transactions contribute a significant portion of total revenue.

✅ Q-Q Plots showed that the original data was not perfectly normal, while Box-Cox Transformation improved its distribution and suitability for analysis.

✅ PDF and CDF visualizations provided a better understanding of transaction probabilities and spending patterns.

✅ Z-Score analysis helped identify unusually large transactions and measure the likelihood of high-value purchases.

🚀 Conclusion

This project demonstrates the practical use of probability distributions and statistical analysis in understanding e-commerce transaction data. By applying distributions such as Bernoulli, Binomial, Poisson, Log-Normal, and Power Law, along with techniques like Q-Q Plots, Box-Cox Transformation, PDF, CDF, and Z-Score analysis, valuable insights into transaction behavior were obtained.

The analysis showed that transaction amounts are best modeled by the Log-Normal Distribution, while transaction status and transaction frequency are effectively represented by the Bernoulli and Poisson Distributions, respectively. Overall, the project highlights how statistical methods can support better business understanding and data-driven decision-making. 📊💡