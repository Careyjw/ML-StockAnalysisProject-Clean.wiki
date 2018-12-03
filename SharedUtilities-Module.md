# SharedUtilities Module  
>  
> Created on Nov 27, 2018  
>  
> @author: Colton Freitas  
> @summary:  
>  
> Contains functions shared between downloading methods  

## Dependencies (Imports)  
> import urllib.request as ureq  
> HTTPError from urllib.error  

## Classes  
SourceDataStorage:  
> __init__(self, sourceName):  
> > Initializes the data storage object  
> > @param sourceName: Name of the source of the data  
> > @type sourceName: String  
>   
> 
> addTickerDataStorage(self, storage):  
> > Adds the TickerDataStorage object to the SourceDataStorage  
> > @param storage: Filled TickerDataStorage object  
> > @type storage: TickerDataStorage  
>   
> 

TickerDataStorage:  
> __init__(self, ticker):  
> > Intializes the data storage object  
> > @param ticker: Stock ticker object stores data for  
> > @type ticker: String  
>   
> 
> addData(self, dataArray):  
> > Adds the supplied data to the storage  
> > @param dataArray: Data of the day being added  
> > @type dataArray: Array  
> > @format dataArray: [hist_date:datetime.datetime,  
> > high_price:float,  
> > low_price:float,  
> > opening_price:float,  
> > close_price:float,  
> > adj_close:float,  
> > volume_data:int]  
>   
> 

