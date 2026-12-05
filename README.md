**Smart Mobility & Ride Analytics**
**Project Overview**
This project analyzes a ride-hailing business dataset using concepts from Mathematics for Data Science, Probability, Statistics, and Hypothesis Testing.
The objective is to uncover operational insights, validate business assumptions, and support data-driven decision-making through analytical techniques.
The analysis includes data preparation, exploratory data analysis, linear algebra applications, probability analysis, statistical inference, and hypothesis testing.

**Problem Statement**
Analyze a real-world ride-hailing dataset to identify operational patterns, customer behavior, and business performance indicators using mathematical and statistical methods.
The project aims to answer business questions such as:
Does trip distance significantly affect fare amount?
Are premium rides more expensive than economy rides?
Do peak-hour rides generate higher revenue?
Can ride demand probabilities be estimated for different ride categories?
Which operational factors are most strongly related to business performance?
Can statistical evidence support pricing or service improvements?

**Tools and Libraries Used**
Python, NumPy, Pandas, Matplotlib, Seaborn, SciPy.

**Data Preparation and Cleaning**
The data set inspected for:
Missing values, Duplicate records, Data types, Statistical summary.

**Findings**
No missing values were present.
No duplicate records were found.
The dataset was clean and ready for analysis.

**Mathematics for Data Science**
Eigenvalues and Eigenvectors: Eigenvalue decomposition was applied to the covariance matrix to identify dominant patterns and feature relationships within the dataset.

**Probability Analysis**
Basic Probability: Ride demand probabilities were estimated for: Premium Rides
Conditional Probability: Conditional probabilities were calculated to answer questions such as: P(Premium\mid Peak)
Probability of a ride being Premium given that it occurred during Peak hours.
Bayes' Theorem: Bayes' theorem was used to estimate reverse conditional probabilities such as: P(Peak\mid Premium)
Probability that a ride occurred during Peak hours given it was Premium.

**Statistical Analysis**
**Descriptive Statistics**
The following measures were calculated:
Mean, Median, Variance, Standard Deviation, Skewness & Kurtosis.

**Inferential Statistics**
Correlation Analysis : Correlation analysis was performed to identify relationships between numerical variables.
Pearson Correlation Test used to evaluate relationships between: Customer Rating and Fare Amount
Two-Sample Tests used to determine whether Premium rides are more expensive than Economy rides.
Peak and Non-Peak rides differ significantly in revenue.
Confidence Intervals: 95% confidence intervals were calculated to estimate population parameters such as average fare amount.
Bootstrapping: Bootstrapping was applied to assess the stability and reliability of sample statistics.

**Key Insights**
No missing values or duplicate records were found in the dataset.
Ride demand probabilities differ across ride categories.
Customer Rating showed very weak relationships with Fare Amount, Trip Distance, and Surge Multiplier.
Statistical tests helped validate whether observed differences were significant or due to random variation.
Confidence intervals and bootstrapping provided additional support for business decision-making.

**Conclusion**
This project demonstrates the practical application of Mathematics for Data Science, Probability, Statistics, and Hypothesis Testing in solving
real-world ride mobility business problems. The findings provide actionable insights that can support operational improvements, pricing strategies, 
and data-driven decision-making.
