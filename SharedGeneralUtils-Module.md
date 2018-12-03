# SharedGeneralUtils Python Module

## Dependencies (Imports)
> ConfigParser, NoSectionError, NoOptionError from configparser

## Functions
write_default_configs(parser, file_position):  
> Creates the default configuration file in file_position with default values  
>    
> :param parser: ConfigParser object to write default configuration with  
> :param file_position: String containing the path of the file to write the configuration to  

config_handling():
> Does all of the configuration handling using the configparser package  
> This uses a file location hard-built into this module, namely configurationFileLocation  
> This function has the ability to write said file as well with default values  
> @return: List of login credentials  
> @rtype: [String, String, String, String]  

get_stock_list():
> Obtains a list of all stock tickers to attempt to download

## Stored Data
> stockTickerFileLocation = "../configuration_data/stock_list.txt"  
> configurationFileLocation = "../configuration_data/config.ini"