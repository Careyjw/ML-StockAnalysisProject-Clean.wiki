# YahooDataDownloader Module  
>  
> Created on Nov 27, 2018  
>  
> @author: Colton Freitas  
> @summary:  
>  
> Contains specialized methods to download stock data from Yahoo  

## Dependencies (Imports)  
> openURL from .SharedUtilities  
> datetime as dt from datetime  
> TickerDataStorage from StockDataDownloader.SharedUtilities  

## Contained Data  
> crumbURL = 'https://finance.yahoo.com/quote/AAPL?p=AAPL'  
> baseURL = 'https://query1.finance.yahoo.com/v7/finance/download/{0}?period1={1}&period2={2}&interval=1d&events=history&crumb={3}'  

## Functions  
getDataFromURL(url, ticker, cookie):
> Obtains data from the URL  
> @param url: URL to obtain data for  
> @type url: String  
> @param ticker: Ticker to assign to the data storage object  
> @type ticker: String  
> @param cookie:  
>  
> Cookie to use for connection to Yahoo Servers  
> Obtained from getCookieAndCrumb  
> @type cookie: String  
> @return: Data storage object containing the retrieved data  
> @rtype: TickerDataStorage  

