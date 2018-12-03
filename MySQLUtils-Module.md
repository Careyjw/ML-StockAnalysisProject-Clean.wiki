# DataProcessingUtils Module  
>  
> Created on Nov 27, 2018  
>  
> @author: Colton Freitas  
>  
> @summary:  
>  
> This file should contain classes and functions used to process data stored in the database  
> Into a usable format for machine learning training and clustering  

## Dependencies (Imports)  
> MYSQLDataManipulator, stockListTableColList, database, tableNameBaseString from DatabaseUtils.MySQLUtils  
> SourceDataStorage, TickerDataStorage from StockDataDownloader.SharedUtilities  
> datetime as dt from datetime  

## Contained Data  
> LimitedNumericChangeSourceID = "LimitedNumericChangeCalculator"  
> MovementDirectionSourceID = "MovementDirectionCalculator"  
> PercentageChangesSourceID = "PercentageChangesCalculator"  

## Functions  
calculatePercentageChange(x, y):
> Calculates the percentage change between x and y  
> @type x: float  
> @type y: float  
> :NOTE:  
>  
> This function uses special logic for when one or both of the parameters are zero  
> These cases are handled accordingly:  
> if x == y == 0:  
> return 0  
> if x == 0 and not y == 0:  
> return 100  
> if not x == 0 and y == 0:  
> return -100  

## Classes  
DataProcessor:  
> __init__(self, login_credentials):  
> >  
> > @param login_credentials: List of credentials in format specified below  
> > @format login_credentials: [host, user, password, database (can be None)]  
>   
> 
> calculatePercentageChanges(self, column, startDate = None, endDate = None):  
> > Calculates the Limited Numeric Change (defined below) for all stocks in database  
> > @param column: Name of database table column to extract data from.  
> > @param startDate: Starting date of the period to calculate changes with.  
> > @type startDate: datetime.datetime  
> > If None, then all dates until the ending date are used.  
> > @param endDate: Ending date of the period to calculate changes with.  
> > @type endDate: datetime.datetime  
> > If None, then all dates from the starting date until the most recent date  
> > (in relation to the current time) stored in the database  
> > @return: SourceDataStorage object containing the returned data  
> > @storageFormat:  
> >  
> > TickerDataStorage.data format: [ [date0, change0], [date1, change1] ... [dateN, changeN]]  
> >  
> > @define LimitedNumericChange:  
> >  
> > If day 1 = 3.5 and day 2 = 3.0,  
> > then the Limited Numeric Change between them is (3.0 - 3.5) / 3.5, or -.1428...  
> > If day 1 = 0 and day 2 > 0,  
> > then the Limited Numeric Change between them is 100%  
> > and day 2 < 0, then the Limited Numeric Change between them is -100%  
> > If day 1 = 0 and day 2 = 0,  
> > then the Limited Numeric Change between them is 0% (as expected, instead of an exception)  
>   
> 
> calculateLimitedNumericChange(self, column, startDate=None, endDate=None):  
> > Calculates the Limited Numeric Change (defined below) for all stocks in database  
> > @param column: Name of database table column to extract data from.  
> > @param startDate: Starting date of the period to calculate changes with.  
> > @type startDate: datetime.datetime  
> > If None, then all dates until the ending date are used.  
> > @param endDate: Ending date of the period to calculate changes with.  
> > @type endDate: datetime.datetime  
> > If None, then all dates from the starting date until the most recent date  
> > (in relation to the current time) stored in the database  
> > @return: SourceDataStorage object containing the returned data  
> > @storageFormat:  
> >  
> > TickerDataStorage.data format: [ [date0, change0], [date1, change1] ... [dateN, changeN]]  
> >  
> > @define LimitedNumericChange:  
> >  
> > If day 1 = 3.5 and day 2 = 3.0,  
> > then the Limited Numeric Change between them is (3.0 - 3.5) / 3.5, or -.1428...  
> > If day 1 = 0 and day 2 > 0,  
> > then the Limited Numeric Change between them is 100%  
> > and day 2 < 0, then the Limited Numeric Change between them is -100%  
> > If day 1 = 0 and day 2 = 0,  
> > then the Limited Numeric Change between them is 0% (as expected, instead of an exception)  
>   
> 
> calculateMovementDirections(self, column, startDate=None, endDate=None):  
> > Calculates the Movement Directions(defined below) for all stocks in database  
> > @param column: Name of database table column to extract data from.  
> > @param startDate: Starting date of the period to calculate changes with.  
> > @type startDate: datetime.datetime  
> > If None, then all dates until the ending date are used.  
> > @param endDate: Ending date of the period to calculate changes with.  
> > @type endDate: datetime.datetime  
> > If None, then all dates from the starting date until the most recent date  
> > (in relation to the current time) stored in the database  
> > @return: SourceDataStorage object containing the returned data  
> > @storageFormat:  
> >  
> > TickerDataStorage.data format: [ [date0, movement0], [date1, movement1] ... [dateN, movementN]]  
> >  
> > @define Movement Directions:  
> >  
> >  
> > if day 1 = x and day 2 ~= day 1,  
> > (where ~= is a tolerance of +-1%)  
> > then the Movement Direction is "stag"  
> > if day2 < day 1  
> > then the Movement Direction is "down"  
> > if day2 > day 1,  
> > then the Movement Direction is "up"  
>   
> 
> getMovementPercentage(x):  
>   
> 
> getRawData(self, columnList, startDate=None, endDate=None):  
> > Obtains raw data for all tickers stored in the database  
> > @param columnList: List of database table columns to extract data from.  
> > @param startDate: Starting date of the period to calculate changes with.  
> > @type startDate: datetime.datetime  
> > If None, then all dates until the ending date are used.  
> > @param endDate: Ending date of the period to calculate changes with.  
> > @type endDate: datetime.datetime  
> > If None, then all dates from the starting date until the most recent date  
> > (in relation to the current time) stored in the database  
> > @return: list of TickerDataStorage objects containing the data returned  
>   
> 
> genTrainingExamples(self, trainingDataList, targetDataList, numTrainingDataPerTargetData = 5):  
> > Takes list of training and target data and generate training examples to be used by machine learning models in this project  
> >  
> > :param trainingDataList: List of trainingData to generate training examples from  
> > :param targetDataList: List of target data to generate training examples from  
> > :param numTrainingDataPerTargetData: Number of training data values to be associated with one target value  
> > :raise ValueError: If numTrainingDataPerTargetData <= 0  
>   
> 
> createTrainingDataList(self, data, numTrainingDataPerTargetData = 5):  
> > Takes a list of data and transforms it into a list usable in genTrainingExamples  
> > :param data: List of data to transform  
> > :param numTrainingDataPerTargetData: Number of training data values to be associated with one target value  
> > :return: List usable by genTrainingExamples  
>   
> 
> createTargetDataList(self, data, numTrainingDataPerTargetData=5):  
> > Takes a list of data and transforms it into a list usable in genTrainingExamples  
> > :param data: List of data to transform  
> > :param numTrainingDataPerTargetData: Number of training data values to be associated with one target value  
> > :return: List usable by genTrainingExamples  
>   
> 

TrainingExampleStorage:  
> addData(self, trainList, targetValue):  
> >  Adds singular training example to the contained data set  
> >  
> > :param trainList: List of training values that a model will use to predict the target value  
> > :param targetValue: Value that is "correct" for the provided list of training values  
>   
> 
> getX(self):  
> > Returns a list of the training data contained in this object  
>   
> 
> getY(self):  
> > Returns a list of the target data contained in this object  
>   
> 

