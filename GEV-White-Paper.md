Generated Economic Value calculations in ERPNext
1. Introduction
One of the excellent features of ERPNext is that it contains a wealth of data being captured 
by its daily, consistent use. This makes it possible to distill this information into useful, condensed reports.
One important metric that has garnered widespread use in the past years by large corporations, is what it is known as **Economic Profit**.
It is also known by its moniker: **Economic Value Added®**, coined in by Joel Stern and Bennet Stewart.

The shortest explanation is this:
> Generated Economic Value is the profit that remains after deducting the cost of capital invested to generate that profit.

#2. The Problem

#3. The Solution

##3.1 Installing

##3.2 Configuring

##3.3 GEV Report

###3.3.4 Periodicity Weekly, Monthly, Quarterly, Yearly

##3.4 Dashboard - Drill Down report

##3.5 Target GEV and progress toward target

##3.6 Reference, resources and disclaimer

#4. Under the Hood
To precisely estimate these values, this is what we are planning on doing:

##4.1 Standard, IFRS account configuration (DocType)
We propose that the user configure his/her accounts as per IFRS standards, with our proposed coding scheme, so that it is easier to follow the instructions and minimize errors in calculation.
The configuration page for the GEV module will allow the user to specify which account **nodes** or **groups** will represent the required information.
A clear description for each link field will be furnished, to help the user in choosing the right ones. The user will be able to add this IFRS scheme, and move accounts to new parents under this scheme, to aid in configuraiton.
The account configuration for GEV will be a sectioned DocType, with Rows where each account that must be included (or deducted or a formula applied) will be added or removed.
This gives the freedom to the user, to use a group account only, or all other accounts, except for one or two other accounts. This shall provide clarity.
The user will be able to configure several account configurations, each a different DocType. These account configurations give freedom to quickly change the calculations by including or excluding specific accounts or groups.

A simplified chart of accounts like this:
### Balance sheet accounts:
#### 1. Assets

#### 2. Equity (all these accounts equal GEV_Equity)
02.00 - Issued Capital
02.01 - Retained Earnings
02.02 - Share Premium
02.03 - Treasury Shares
02.04 - Other Equity Interest
02.05 - Other Reserves
02.06 - Total Equity attributable to owners of parent
02.07 - Non- Controlling Interest
02.08 - Miscellaneous equity

#### 3. Liabilities
03.00 - Current
03.01 - Non - Current


### Income Statement Accounts
#### 4. Revenue
04.00 - Revenue
04.01 - Other Income
04.02 - Interest revenue calculated using effective interest method

#### 5. Expenses
05.00.00 - Cost of Goods Sold
05.00.01 - Selling, General and Administrative Expenses
05.00.02 - Other losses (gains)

#### 6. Income Tax
06.00.00 - Income Tax Paid
Description: This fiel is for income tax exclusive use only, any other tax by government shall be considered an expense for consistent calculations.

#### 7. Other accounts

## 4.2 Financial Assumption numbers - Financial Scenarios DocType
https://corporatefinanceinstitute.com/resources/knowledge/finance/what-is-wacc-formula/
WACC = Weighted Average Cost of Capital
WACC = Cost of Equity + Cost of Debt (after tax)
Cost of Equity = Equity Risk Premium x Beta + Risk Free Rate + Country risk premium
Cost of Debt = Average Yield on Debt x Tax Shield
WACC = (E/V x ke) + (D/V x kd) x (1-T)

GEV Will have a DocType named "Financial Assumption Numbers"  where he or she will be able to create several "scenarios" to evaluate.
One scenario can be a tax rate of 5%, another can be a scenario where all else is equal, but the tax rate is 10%. Both yield different results.
The initial scenario will be configured for the user after a few simple questions, to provide a very basic GEV readout. A Scenario can be chosen as "default", for report purposes.


User will have to input:
Tax rate paid over Income (AB: Choice of Tax rate estimated from last period's exercise? or input as a percentage of Operating Profit minus taxes? or manual percentage?)

## 4.3 GEV Report (Page)
The GEV report shall include a section showing the accounts that comprise each calculation for traceability
At the top, the user will be able to filter by:
Account configuration:  Rearden Steel Inc. GEV Account config 2018.
Financial scenario configuration: WACC @ 12.5%, Tax at 5% for 2018
Period: Monthly, Quarterly, Yearly, Year to Date, Last Two Years, Last three years, Last four years, etc.
The report shall then furnish a "GEV" Number in a box, which subdivides visually in

## 4.4 GEV Objectives (DocType)
DocType where user sets GEV objectives for future dates / periods.
One is default or "active".  Others can be added and default status changed..
## 4.5 GEV Target report
GEV Target report will do the same as GEV Report, except it will show differences versus a comparative period.
Account Configuration:
Financial scenario configuration:
Period:
Comparison period(s): If monthly period chosen, user can then select any Monthly Periods available. If Quarterly period chosen, user can compare to other quarterly periods chosen.
Functionality is similar to GEV Report in which users can drill down to the account impacting a metric in the tree style. Aside from the value for period 1 and comparison period a Delta EVA is calculated and shown
making clear what the change was for each category.
Also, the Financial Scenario numbers such as kD and kE will be shown.
Perhaps Multiples?

A disclaimer box in the functions below need to specify that this information is a combination of accounting numbers with financial assumption (scenario) numbers, and should be understood as such, not as definitive numbers

# 7. Formulas
Capital Invested = Equity + long-term debt at the beginning of the period
GEV_Capital_invested = GEV_Equity + GEV_Long-term-debt-beggining-of-period

WACC


#7. Disclaimer
This software portion will offer financial advice, which will be based on assumed values beyond the scope of actual accounting practices.
As such, no implicit warranty is offered, and the information provided is on a best effort basis. The creators of this software are not responsible for any mismanagement
executed on behalf of the users of this data. Furthermore, we recommend that common sense prevail when doubtful about the information provided by this software.
