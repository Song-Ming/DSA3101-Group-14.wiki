## Answers to the 10 Business Questions

### Business Question 1: How can we segment customers effectively based on their banking behavior and preferences?

Data and Analysis: To segment customers based on banking behaviour, we analysed customer demographics, financial details, and past campaign interactions. Data preprocessing included handling missing values, encoding categorical variables, and standardising numerical features. Finally, we applied K-Means clustering (k=3), with PCA for visualisation.

Key Insight: We identified 3 distinct customer segments. Cluster 0 consists mainly of working professionals such as blue-collar and service workers, with low engagement in term deposits. Cluster 1 has a larger proportion of retirees and students and has the highest subscription rates for term deposits, indicating a preference for low-risk financial products. Cluster 2 shows moderate engagement, the highest loan burden, and low responsiveness to past campaigns.

Business Impact: From a business perspective, Cluster 0 should be targeted with affordable savings plans and accessible investment products since they are more budget-conscious customers. Companies could consider reinforced messaging on long-term investment options for Cluster 1. Cluster 2 requires personalised loan restructuring or flexible repayment solutions to re-engage them. Implementing these strategies can enhance customer engagement and improve marketing effectiveness.


### Business Question 2: What factors are most strongly correlated with customer engagement in marketing campaigns?

Data and Analysis: Since the data contains both categorical and numerical variables, we decided to use Predictive Power Score (PPS) for our analysis. PPS estimates the ability of each variable to predict the target (subscribed) using decision trees. We chose PPS as it is data type agnostic and can detect non linear relationships. 

Key Insight: From our analysis, we found that variables such as ‘job type’ and ‘marital status’ had little predictive power. Instead, the variables with the highest predictive power were social economic variables such as ‘price.idx’, as well as variables related to previous campaigns such as ‘poutcome’ which is the outcome of the previous marketing campaign. ‘Age’ and ‘Month’ also had a small amount of predictive power.

Business Impact: We propose tracking poutcome success rate, price index trends, and campaign month performance as key metrics for monitoring customer engagement over time. These indicators are most predictive of customer engagement and can help refine targeting strategies in future campaigns.


### Business Question 3: How do customer behaviors vary across different segments?

Data and Analysis: Utilizing various data visualization techniques, we analysed behavioral patterns related to level of engagement, engagement factors and education levels. One key visualization is a correlation bar chart to understand the impact of previous interactions and contact frequency on subscription rates.

Key Insights: Cluster 0 are least engaged in term deposits as they are not targeted by marketing campaigns. Cluster 1 is highly responsive to past marketing campaigns due to frequent contact. While Cluster 2 is the least responsive to campaigns. Using our exploratory visualizations, we could see that previous interactions positively correlate with subscription rates, while excessive contacts and prolonged gaps between campaigns have negative correlations. Additionally, higher education levels correlate with a greater likelihood of term deposit subscriptions.

Business Impact: To enhance campaign success, high-return investment opportunities should be targeted at Cluster 0 with high financial potential. While low-risk, long-term savings plans should be marketed to Cluster 1. Lastly, flexible loan products can be designed to re-engage Cluster 2.


### Business Question 4: What are the key performance indicators (KPIs) for assessing the success of marketing campaigns?**

Data and Analysis: To assess the success of marketing campaigns, we focused on 2 KPIs which could be obtained from the data; conversion rate and retention rate. To calculate these metrics, we split the dataset based on ‘poutcome’ and calculated the fraction of ‘subscribed’ == ‘yes’ for each subset. A third KPI, ROI, can be used to assess the efficiency of each campaign per subscription. This will be elaborated on in a subsequent question.

Key Insight: Conversion rate measures the proportion of new customers who subscribed after the marketing campaign excluding those who already subscribed in previous campaigns. Retention rate measures how well the current campaign retains customers who previously subscribed. 

Business Impact: Analysing these KPIs lets us compare the performance of the current campaign with the previous one. This allows data-driven optimisation to improve marketing strategies and increase engagement.


### Business Question 5: How can real-time segmentation improve customer targeting and marketing effectiveness?

Data and Analysis: We generated simulated customer data, mimicking real-time entries with randomly assigned demographic and campaign-related attributes. The raw data is pre-processed like the training data ensuring consistency. It is then assigned a cluster label using the pre-trained K-means model and updated in the dataset. To ensure accuracy, the model is retrained after 500 new entries to incorporate the latest customer data and adjust to shifts in customer behavior or demographics.

Key Insight: Real time segmentation allows the bank to identify high-intent customers and deliver personalized marketing messages. It also makes the model responsive to changes in customer preferences and engagement patterns, enabling timely adjustments in marketing strategies, improving conversion rates. 

Business Impact: This increases customer satisfaction by ensuring marketing messages are tailored to the customer’s potential interests and boost marketing effectiveness by delivering the right message to the right customer at the right time.


### Business Question 6: How can we predict individual customer preferences and needs for marketing purposes?

Data and Analysis: We used customer demographics and campaign data to build a predictive model using Random Forest to predict their preference for housing and personal loans. 

Key Insight: The key determinants for housing loans are age and contact communication type. Customers under 24.5 years old who primarily communicate via telephone are more likely to take out a housing loan. For personal loans, the key factors are age and existing housing loan status. Customers under 57 years old who already hold a housing loan are more inclined to apply for a personal loan

Business Impact: To boost business, we should create advertisements that target young people who are using the telephone, and consider investing more in ads on social media. For those people who have taken a personal loan and are below age 57, we could recommend them to take a personal loan.


### Business Question 7: What strategies can we implement to optimize marketing campaigns in real-time?

Data and Analysis: We used K-means clustering of the economic variables to investigate relevant products based on the current economic outlook. The clustering is validated using Silhouette Score (>0.5) to ensure well defined groupings. We also looked into the engagement metrics like day of week, month and contact method to find out the most responsive parameters within each economic cluster. 

Key insights: Customer responses to marketing campaigns vary based on economic conditions. Cluster 0 represents customers with a negative economic outlook, where credit defaults are present, and housing and personal loan uptake is the lowest. This indicates customers’ reluctance to adopt new financial products in this economic condition. Cluster 1 has the highest subscription rate to term deposits while Cluster 2 shows the highest rates of housing and personal loans.

Business Impact: Banks can potentially increase conversion rates by implementing the most relevant offers (term deposits, housing, personal loan) at the right time for future campaigns. This also reduces marketing costs by avoiding poorly timed customer interactions. Banks can also enhance campaign effectiveness using A/B testing and further refine offers and strategies within each cluster. 


### Business Question 8: How can we measure and maximize the return on investment (ROI) for personalized marketing efforts?

Data and Analysis: We analyzed campaign ROI using the formula: ROI = (Customer Lifetime Value (CLV) - Acquisition Costs) / Acquisition Costs * 100. CLV is estimated using behavioral and demographic factors, which measures the success of engagements and subscription of term deposits. CLV is reduced for riskier customers indicated by history of default, or low campaign success rates. Acquisition costs are calculated based on the number and duration of contact attempts, with higher rates applied to cellular calls due to increased cost.

Key Insight: Despite higher costs, cellular contacts yield higher ROI than telephone contacts due to better conversion rates. University graduates, singles, and students consistently show higher ROI, making them ideal targets for increased efforts in marketing. 

Business Impact: Targeting these high-ROI demographics with personalized marketing and prioritizing cellular contact for outreach could significantly enhance the overall efficiency of marketing campaigns.


### Business Question 9: How can we balance personalization with cost-effectiveness in marketing campaigns?

Data and Analysis: Looking into the ROI values of each customer, we segment them based on low, medium and high ROI segments (25th, 50th, 75th percentiles). Within each cluster, we conduct feature importance analysis using decision trees to find out features most predictive of respective ROI. 

Key Insight: We determined that customers with higher education levels, such as university degree holders, tend to yield higher predicted ROI. In contrast, the low ROI segment is predominantly made up of students or retired individuals, who generally have lower purchasing power. 

Business Impact: We can allocate marketing budgets effectively based on the predicted ROI of the customers in this approach. Direct, personalised offers and campaigns can be tailored to high ROI segments while automated or low-cost approaches can be implemented for low ROI segments, to ensure better resource allocation. 


### Business Question 10: How can we use machine learning to predict and mitigate customer churn?

Data and Analysis: Firstly, we had to define churn since there was no specific feature attributed to churn and decided to use [‘poutcome’ == ‘failure’ & ‘subscribed’ == ‘no] as our definition. To predict churn, we analyzed customer demographics, engagement metrics, and past interactions with the company and built a logistic regression model.

Key Insight: The key predictors of churn were ‘previous’ and ‘pdays’, where customers contacted frequently (5-6 times) and have not been contacted for an extended period were more likely to churn. Short call durations also increased churn. Additionally, lower CPI and CCI indicated higher churn, reflecting economic uncertainty's impact on customer decisions.

Business Impact: To reduce churn, we can optimize contact frequency, and increase effort in marketing through longer, meaningful conversations. During economic downturns, we can boost engagements with flexible offers. We can also identify at-risk customers early using this predictive model and implement targeted retention strategies like personalized offers and loyalty programs.