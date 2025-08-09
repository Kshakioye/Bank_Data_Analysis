#### Problem Statement

Provided with a dataset containing key demographic and financial details of bank customers. There is a goal is to analyze the dataset to gain insights into customer behavior, financial standing, and engagement patterns.

#### Objectives

To analyze dataset to gain insight into;
-	Customer behavior, 
-	Financial standing, and 
-	Engagement patterns.
To identify trends and patterns in customer engagement
To highlighting potential areas for business improvement

#### Data Overview

The raw dataset contained fields such as **customer information** including; Surame, Customer ID, Age, Gender, and Location **financial performance indicators** including; Credit Score, Balance and Estimated Salary as well as **customer engagement metrics** such as; Tenure and Number of Products. Additionally, it includes whether the customer has exited the bank, has a credit card or remains active as “Exited” , "HasCrCard"and “IsActiveMember” respectively.
Raw dataset came in two distinct csv file format with one carrying customer accoujnt details and the other customer demographic infomation. For a comprehensive analysis, both tables were merge using Pandas produce compound 10004 rows and 14 column dataframe named **"customer_acct"**

Data profiling, cleaning and preparation procedures were carried out to ensure the raw dataset was transformed into a clean and meaningful data for analysis.

#### QUESTIONS

**Demographic Analysis**
1.	Proportion of customers that use the bank products (pie chart: Y = num of product, )
2.	What location holds the highest number of customers? (pie chart)
3.	What is the proportion of male and female customers (pie chart)
4.	What is the percent of present female to male customers?
5.	The distribution of customer age group (pie chart)
6.	What is the ratio of exited and present customers (Pie chart)
7.	How many male customers break their relationship with the bank as opposed to female?
8.	Of the present customers, how many have card?
9.	Of the exited customers, how many have cards?

**Financial Analysis**
1.	Does customer age influence loan eligibility? (Bar chart)
2.	How does customer credit score relate to their geography? (Tabular representation)
3.	How does customer salary influence loan eligibility (Bar chart: Y = estimated salary, X = loan eligibility)?
4.	In what location are the most financially stable customers situated (add credit score to table if it relates positively with salary.  Bar Chart: Y = stability count, X = location)
5.	How does customer age relate to their financial stability? (Bar Chart: Y = stability count, X = age group)

**Behavioral Analysis** 
1.	What is the distribution of product usage by age?
2.	How many young adults have credit cards compared to other age groups?
3.	At what tenure do customer exit the bank the most?
4.	How does customer credit score influence customer loyalty (Bar chart: Y = tenure, X = credit score)
5.	Does customer salary influence loyalty? (Bar chart: Y = salary, X = tenure)

#### INSIGHTS

**Demographic Analysis**
1. Young-adults make up 46% 0f the customer base, 40% are middle-aged adults while 7% and 6% are older adult and seniors respectively.
2. Young adults account for the highest proportion the bank's existing customers, followed by the middle-aged adults, seniors and then older adults.
3. Middle-aged adults exit the bank at a higher rate than other age groups. Senior citizens appear to be more stable customers.
4. The customer base is made up of 55% males and 45% female.
5. Customers who currently keep a relationship with the bank comprise of 43% female and 57% male.
6. More female (56%) have broken their relationship with the bank than male (44%).
7. A larger proportion (50%) of the customer reside in France, and an equal proportion (25% each) of customers reside in Germany and Spain.

**Financial Analysis**
1. France customers have a high loan eligibility than the other two locations (Germany, Spain)
2. Age appears not to have a consequential influence on loan eligibility
3. The relationship between salary and credit score (loan eligibility) is neutral.
4. In spite of having very high numbers of low-stability individuals, young adults are the must financially stable age group.
5. Germany is the most financially stable location

**Behavioural Analysis**
1. A significantly large number of customers use just one of the bank products. However, only 60 use all four products offered.
2. Customer churn may be influenced by credit card availability
3. Older adults and seniors seem unable to relate to the products offered
4. Credit score doesn’t appear to drastically change the distribution pattern of loyalty types.
5. Salary/income has little influence on customer loyalty

#### COUNCLUSION
In conclusion, while France has the major bulk of the bank customer base and highest combined credit score, there is no direct relation of the numbers to the individual customer financial stability. By age, young adults and middle-aged adults are the most financially stable customers. 
Many of the exited customers had no credit cards, this indicates a potential influrnce relationship between credit card ownership and customer churn. Additionally, salary and credit score have no upward or downward relationship with customer loyalty and loan eligibility is not influenced by age no customer income.

#### RECOMMENDATIONS

- Create awareness campaigns around unpopular products
- Upgrade the existing products as necessary 
- To increase customer-base, targeted campaigns and adverts should be directed towards Spain and Germany
- The bank should invest in educating its customers on attaining and maintaining higher credit scores
- Marketing of more products and services should be be directed to - Germany to increase customer interaction with the bank and to increase Germany customer base
- Products such as long-term investment plans should be developed and targeted at young adults. This will boost customer loyalty.
- More product marketing should be directed at young and middle-aged adults, as they have a higher use tendency
- Older adult and seniors use-friendly products should be developed.
- Actively engage customers within the first and nineth tenure through campaigns, mails and promotions.
- Active customers without credit cards should be provided with appropriate one (across age groups as well).
- Improve on customer experience, product value, incentives to increase customer loyalty.


