# Insurance-data
This project simulates historical car insurance policy sales and claims activity for an insurance company.
The objective is to generate realistic datasets and perform analytical evaluation to understand profitability, claim patterns, and risk exposure.

The project demonstrates skills in data simulation, data analysis, and business insights generation using Python.

Tools & Technologies

Python

Pandas

NumPy

Jupyter Notebook / VS Code

Dataset Description
1. Policy Sales Data

Simulated dataset representing car insurance policies purchased in the year 2024.

Key characteristics:

Total customers: 1,000,000

Vehicle value: ₹100,000

Premium: ₹100 per year of policy tenure

Policies distributed evenly across all days in 2024.

Policy tenure distribution:

Tenure	Percentage
1 Year	20%
2 Years	30%
3 Years	40%
4 Years	10%

Columns in dataset:

Customer_ID

Vehicle_ID

Vehicle_Value

Premium

Policy_Purchase_Date

Policy_Start_Date

Policy_End_Date

Policy_Tenure

2. Claims Data

Simulated dataset representing insurance claims.

Rules used for claim simulation:

Claims in 2025

Vehicles purchased on 7th, 14th, 21st, and 28th of each month become defective.

30% of those vehicles file a claim.

Claim date = policy start date.

Claim amount = 10% of vehicle value (₹10,000).

Claims in 2026

Between Jan 1 2026 – Feb 28 2026

10% of vehicles with 4-year policy tenure file a claim.

Claims distributed evenly across the period.

Columns in dataset:

Claim_ID

Customer_ID

Vehicle_ID

Claim_Amount

Claim_Date

Claim_Type

Key Insights

Policies with longer tenure contribute higher overall premium revenue.

Claims are concentrated on vehicles purchased on specific dates, indicating simulated defect patterns.

4-year policies introduce long-term liability risk due to extended coverage period.

The claim-to-premium ratio helps identify which policy tenures are more profitable or riskier.
