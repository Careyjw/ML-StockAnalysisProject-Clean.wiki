# ModelTrainingPipeline Module  
>  
> Created on Nov 27, 2018  
>  
> @author: Colton Freitas  

## Dependencies (Imports)  
> pool from multiprocessing  
> sleep from time  

## Classes  
ModelTrainingPipeline:  
> __init__(self, max_processes, login_credentials, numClusteringProcesses = None, numTrainingProcesses = None):  
> > Constructor  
> >  
> > @param max_processes: Maximum number of processes to be created in the training process  
> > @param login_credentials: Login Credentials for the database accessing objects inside this class  
> > @param dataSelectionMethodID: ID of the data selection method. See setDataSelectionMethod  
> > @param numClusteringProcesses: Number of processes to be used for clustering, or None to automatically set value  
> > @param numTrainingProcesses: Number of processes to be used for training, or None to automatically set value  
>   
> 
> usePipeline(self, stockList, trainingFunction, trainingFunctionArgs, clusteringMethod = None):  
> > Handles clustering and use of training function for all tickers  
> > @param stockList: List of stock tickers to create models for  
> > @param trainingFunction: Function to be used for training models  
> > @type trainingFunction: Function  
> > @param trainingFunctionArgs: List type object for training function parameter passing  
> > This will be passed directly into the trainingFunction, so it is intended to be used  
> > For parameters that should be available and the same for all trainingFunction calls  
> > @param clusteringFunction: Either None or Function to be used for clustering stocks together  
> > If None, then default clustering method in this class is used  
> >  
> > :ClusteringFunctionArgumentList:  
> > Function header is identical to __clusterStocksIntoTrainingGroups  
> >  
> > :TrainingFunctionArugmentList:  
> > <functionName>(trainingTickers : TrainingGroup, trainingFunctionArgs : list, loginCredentials : list)  
> > All training functions must have this function header, otherwise they will fail  
> >  
> > @return: List of return values from training functions  
>   
> 

TrainingGroup:  
> __init__(self, primaryTicker):  
> > @param primaryTicker: The main ticker.  
> > All other tickers in this class will be used to train a model to predict the primary ticker  
>   
> 
> addTicker(self, ticker):  
> > Adds a ticker to the trainingTickers list'  
> > self.trainingTickers.append(ticker)  
>   
> 

