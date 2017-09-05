# Data spreadsheets introduction
* 'HL funds data.xlsx' - accumulation and income monthly splits (from Morningstar), bid prices, fund size, No. of SIPP, ISA and F&S accounts, LSE main market monthly trades and value
* 'NNB data.xlsx' - net new business data from HL reports and trading update (it is assumed that quarterly net new business is distributed equally across 3 months, client number each month (this is for paper statement revenue calculation)
* 'index and hl price data.xlsx' - indices prices, HL prices from Eikon, overnight and annual GBP Libor from [LIBOR](https://fred.stlouisfed.org/categories/33003)
* 'financial report data.xlsx' - annual and semi annual results including AUA, revenue and costs, model use it to overwrite some numbers
* 'control panel.xlsx' - Assumptions, inputs that change the costs and revenue estimation ultimately. This includes half year growth rate of revenues and costs, annual margin of some of the revenue based on AUA, net new business distribution across different AUA type, % of net new business as % of the total asset, compound annual growth rate for future AUA.

control panel spreadsheet is all you need to deal with to make scenario analysis with the model. 

# Internal inputs
    general.recent_end_year
This is an integer input, it is basically the year of the last issued result date. For example, if the last result is for Dec-2016, even though it is 2017 financial year for HL we need to put down 2016.  

    general.last_result_month
This is an integer input, it is either 12 or 6, if the last issued result is an annual result then put down 6, otherwise put down 12.

    general.fund_distribution_cols
    general.fund_distribution_values
These are the distribution of the funds sits on vantage, HL stopped issuing this data since June-2017 result, therefore we assume it remain statics as of now.

    general.nnb_quarterly_dist
This is the quarter net new business distribution

    general.account_cash_dist
This is the distribution of cash on vantage into different account types (sipp, isa, f&s)

    general.client_number_growth_semi
This is the assumed semi-annually growth rate for client number

    general.paper_client_pcent
This is the proportion of clients that sign up for paper statement services

    general.paper_charge_semi
This is the charge for paper statement semiannually, it is £10 at the moment

    discf.dcf_period
This is the No. of years the discounted cash flow model use to predict its DCF

    discf.perpetuity_growth_rate
This is the Gordon growth rate - long term growth rate

    discf.no_of_shares
This is the No. of shares floating in the market at the moment

    discf.net_debt_cash
This is the net debt&cash, positive number means cash and negative number means debt

    discf.discount_rate
This is the assumed WACC, since HL has no debt it is the cost of equity
    
# Libraries introduction
* general.py - This is a library that contains internal inputs that needs user to amend every half year or so (infrequent update), it also contains some useful functions that model uses to perform its algorithms
* data_accessing.py - This is a library that pull and name data, the data come from the spreadsheet as of now, Charles will look to integrate this into the database in the company's server in the future
* vantage.py and discretionary_aua.py are libraries are deal some of the intermediate calculations
* combined.py is the library that return some of the important result such as net new business estimation and actual figures and monthly AUA.
* revenue.py and costs.py are the libraries that return estimated annual/semi-annually revenue and costs figures
* consolidated.py is the library that return the revenue and costs in a same structure as HL's data in the semi-annual issued data pack (for analysis purposes), it can also return the comparison between actual and estimated figures in a desired format.
* discf.py is the library that perform discounted cash flow valuation and compute a fair value price, it also contain some inputs for the use of DCF valuation

# Functions introduction
    general.compound_growth_rate(rate, freq='Monthly', to_annual=False)
This is the function that converts a rate into a compounded rate given a frequency (or the other way round). For example, if you have an annual rate of 6% that you wish to convert it to monthly compounded rate, you could type: 

    general.compound_growth_rate(0.06, freq='Monthly', to_annual=False)
The freq can have any of the following ['Daily','Monthly','Quarterly','Semi_annually'], if to_annual is True then the function is converting a monthly rate to an annual rate.

    discretionary_aua.get_composite_return(data_dic)
This function returns the monthly composite returns of HL funds according to the accumulation and income unit splits and the monthly returns of each funds. (since the last result)

    vantage_aua.other_funds_composite_return(data_dic)
This function returns the monthly composite returns of other funds on vantage since the last result.

    combined.total_nnb(data_dic, input_dic)
This function returns the total net new business since the last result (including actual and estimated)

    combined.nnb_distribution(data_dic, input_dic)
This function returns the net new business distributed across different types of asset

    combined.total_aua(data_dic, input_dic)
This function returns the total AUA

    revenue.semi_revenue(data_dic, input_dic)
This function returns the revenue semi-annually in model structure

    revenue.annual_revenue(data_dic, input_dic)
This function returns the annual revenue in model structure

    costs.semi_costs(input_dic)
This function returns the semi-annual costs

    costs.annual_costs(input_dic)
This function returns the annual costs

    consolidated.revenue_analysis(data_dic, input_dic)
This function returns the semi-annual revenue in HL's structure

    consolidated.annual_revenue_analysis(data_dic, input_dic)
This function returns the annual revenue in HL's structure

    consolidated.costs_analysis(input_dic)
This function returns the semi-annual costs in HL's structure

    consolidated.annual_costs_analysis(input_dic)
This function returns the annual costs in HL's structure

    consolidated.get_revenue_compare(data_dic, input_dic, True, year=[2017,2018])
This function returns the revenue comparison between estimated numbers and actual numbers in HL's structure given a set of years, True means the function will return the semi-annual figures

    consolidated.get_costs_compare(input_dic, True, year=[2017,2018])
This function returns the costs comparison between estimated numbers and actual numbers in HL's structure given a set of years, True means the function will return the semi-annual figures
    
    consolidated.get_nnb_compare(data_dic, input_dic, year=[2017,2018])
This function returns the net new business in HL's structure

    consolidated.get_aua_compare(data_dic, input_dic, year=[2017,2018])
This function returns the AUA in HL's structure

    discf.disc_cash_flow(data_dic, input_dic)
This function returns the discounted cash flow values

    discf.fair_value(data_dic, input_dic)
This function returns the fair value of the company

# Front-end notebook
* front_end.ipynb is the file that user needs to open in order to perform calculation and presenting results.
* After the first two tabs which they pull data, user can perform any function he likes in the following tabs.
    


