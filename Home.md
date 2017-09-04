# Data spreadsheets introduction
* 'HL funds data.xlsx' - accumulation and income monthly splits (from Morningstar), bid prices, fund size, No. of SIPP, ISA and F&S accounts, LSE main market monthly trades and value
* 'NNB data.xlsx' - net new business data from HL reports and trading update (it is assumed that quarterly net new business is distributed equally across 3 months, client number each month (this is for paper statement revenue calculation)
* 'index and hl price data.xlsx' - indices prices, HL prices from Eikon, overnight and annual GBP Libor from [LIBOR](https://fred.stlouisfed.org/categories/33003)
* 'financial report data.xlsx' - annual and semi annual results including AUA, revenue and costs, model use it to overwrite some numbers
* 'control panel.xlsx' - Assumptions, inputs that change the costs and revenue estimation ultimately. This includes half year growth rate of revenues and costs, annual margin of some of the revenue based on AUA, net new business distribution across different AUA type, % of net new business as % of the total asset, compound annual growth rate for future AUA.

control panel spreadsheet is all you need to deal with to make scenario analysis with the model. 

# Functions introduction

    discretionary.get_composite_return(data_dic)
This function returns the monthly composite returns of HL funds according to the accumulation and income unit splits and the monthly returns of each funds. (since the last result)
    vantage_aua.get_composite_return(data_dic)
This function returns the monthly composite returns of other funds on vantage since the last result
    


