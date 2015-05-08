# Options Scraper

The purpose of this project is to scrape the web for stock data, and algorithmically determine what options to buy/sell. We're looking mostly for low risk, low reward strategies.

At the moment, we have a basic Express app set up.  The server does all the heavy lifting - scraping and calculating using python and javascript.  The client will be able to request recommendations based upon some risk parameters (TBD).

The project will have multiple parts.  This is a preliminary rundown of the modules we've discussed so far.

Today we want to discuss these parts, decide who's working on what, then get to coding.

## Options Chain Scraping
Using Google's API to grab options chains for large swathes of stock tickers.  This data is then used to calculate volatility. This can be done in JS.

## Volatility Calculation 
Using [Mibian](http://code.mibian.net/) to calculate the volatility of options.  Mibian needs the following information to calculate this:
+ underlying price
+ strike price
+ interest rate
+ days to expiration
+ option premium

## Semantic Analysis
Using some set of news or relevant information we will possibly find a correlation between what the market thinks and whether or not the media is behind or ahead of some movement of stock prices. This can be done with several methods and the path to achieving this goal is not set in stone.

## Similarity Graph
We may find use in analyzing how closely correlated the movement of stock prices of certain stocks (particularly at earnings) are to the movement of stock prices of companies that are similar in function.
For example if one tech company does well at earnings how does that seem to effect the other tech companies at earnings? An analysis of how closely coupled the sectors are may be influential to predicting options movements.


## Recommendation
All the above parts should feed into a recommendation of which options to buy.  The particulars of this recommendation are TBD.