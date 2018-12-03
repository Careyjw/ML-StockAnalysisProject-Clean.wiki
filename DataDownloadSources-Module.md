# DataDownloadSources Module  
>  
> Created on Nov 27, 2018  
>  
> @author: Colton Freitas  
> @summary:  
>  
> Contains the base methods for downloading data from the data sources  
> These methods will call further sub methods to accomplish their tasks  
> that are not needed to be visible for the calling method(s)  

## Dependencies (Imports)  
> getCookieAndCrumb, buildURL, getDataFromURL from .YahooDataDownloader  
> SourceDataStorage from .SharedUtilities  
> datetime as dt from datetime  

## Functions  
DownloadDataGoogle (tickerList):
> Downloads Stock Data from Google  
> @param tickerList: The list of stock tickers to obtain data for  
> @type tickerList: Array of Strings  
> @return Storage object containing obtained data  
> @rtype: StockDataStorage  
> @status: Not Implemented  

