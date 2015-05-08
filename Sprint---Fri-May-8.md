# Options Scraper

The purpose of this project is to scrape the web for stock data, and algorithmically determine what options to buy/sell. We're looking mostly for low risk, low reward strategies.

At the moment, we have a basic Express app set up.  The server does all the heavy lifting - scraping and calculating using python and javascript.  The client will be able to request recommendations based upon some risk parameters (TBD).

The project will have multiple parts.  This is a preliminary rundown of the modules we've discussed so far.

Today we want to discuss these parts, decide who's working on what, then get to coding.

## Options Chain Scraping
Using Google's API to grab options chains for large swathes of stock tickers.  This data is then used to calculate volatility. This can be done in JS.

## Volatility Calculation 
Using [Mibian](http://code.mibian.net/) to calculate the volatility of options.  Mibian needs the following information to calculate this: underlyingPrice, strikePrice, interestRate, daysToExpiration, and optionPremium.

## Semantic Analysis


## Recommendation
All the above parts should feed into a recommendation of which options to buy.  The particulars of this recommendation are TBD.