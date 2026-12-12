# Detecting unusual credit card transactions

**350 of 3,500 transactions (10%) were under $2.** Small charges were common enough in this dataset that the amount alone offered little evidence of unauthorized use.

## Comparing cardholders

I grouped transactions by cardholder and used hvPlot to compare spending over time. Cardholder 18 showed several spending spikes, while cardholder 2 had a more consistent pattern. I would check those spikes against cardholder 18’s own previous purchases.

![Transaction amounts over time for cardholders 2 and 18](Images/Analysis_CH_2_18.png)

## Reviewing corporate card activity

For cardholder 25, I used monthly box plots in Plotly Express to look for unusually large purchases. The request concerned the first quarter of 2018. Within that quarter, January and March showed outliers. February did not. The chart also shows outliers from April through June.

![Monthly spending distributions for cardholder 25](Images/Analysis_Holder25.png)

**Recommended follow-up** — Compare the flagged transactions with merchant records, receipts and cardholder authorization before classifying them as fraud.

<details>
<summary>Original coursework and supporting material</summary>

# Looking-for-Suspicious-Transactions

![fraudster](Images/credit_card_fraudster.jpg)

## Background
Fraud is prevalent these days, whether you are a small taco shop or a large international business. While there are emerging technologies that employ machine learning and artificial intelligence to detect fraud, many instances of fraud detection still require strong data analytics to find abnormal charges.
In this homework assignment, you will apply your new SQL skills to analyze historical credit card transactions and consumption patterns in order to identify possible fraudulent transactions.
You are asked to accomplish three main tasks:


1. Data Modeling: Define a database model to store the credit card transactions data and create a new PostgreSQL database using your model.


2. Data Engineering: Create a database schema on PostgreSQL and populate your  database from the CSV files provided.


3. Data Analysis: Analyze the data to identify possible fraudulent transactions.

## Instructions 1

Using a Jupyter Notebook, your report should do the following:


* Isolate (or group) the transactions of each cardholder.


* Consider the time period 7:00 a.m. to 9:00 a.m.


* Show the top 100 highest transactions during this time period.

## Instructions 2
Some fraudsters hack a credit card by making several small payments (generally less than $2.00), which are typically ignored by cardholders. Count the transactions that are less than $2.00 per cardholder. 

### Question 2


Is there any evidence to suggest that a credit card has been hacked? Explain your rationale.

## Instructions 3
Verify if there are any fraudulent transactions in the history of two of the most important customers of the firm. For privacy reasons, you only know that their cardholders' IDs are 18 and 2.


Using hvPlot, create a line plot representing the time series of transactions over the course of the year for each cardholder. In order to compare the patterns of both cardholders, create a line plot containing both lines. 

### Question 3

What difference do you observe between the consumption patterns? Does the difference suggest a fraudulent transaction? Explain your rationale.

## Instructions 4

The CEO of the biggest customer of the firm suspects that someone has used her corporate credit card without authorization in the first quarter of 2018 to pay quite expensive restaurant bills. You are asked to find any anomalous transactions during that period.


Using Plotly Express, create a series of six box plots, one for each month, in order to identify how many outliers per month for cardholder ID 25.

### Question 4
Do you notice any anomalies? Describe your observations and conclusions.

</details>
