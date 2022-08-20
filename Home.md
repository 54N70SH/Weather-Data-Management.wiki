Welcome to the Weather-Data-Management wiki!
Weather Data Storage and Retrieval

Introduction
The weather data system supports storage of temperature and humidity values from various devices. It also has a device registry and user information.

The data is stored in the MySQL database. The focus of the project is to learn some data modeling in MySQL, and to implement various functionalities based on that.

Each device sends either temperature or humidity data based on its type.

Housekeeping points
This is a minimal example and may not follow some standard practices.
We focus on the main flow, and not much error handling.
To avoid handling command-line arguments, config file paths are hard-coded in the source files - not a general practice.
Program Organization
The simple program is structured in various layers.

 

Data model:
devices table: This stores information about the devices. It has device_id (String), description (String), device_type (String - temperature/humidity) and manufacturer (String) fields. Each device generates only one type of data.
 

weather_data table: This stores the actual weather data. It contains device_id (String), data_value (Decimal), and data_timestamp (Date) fields in each document.
 

 

daily_report table: This table’s data is generated on the fly, when aggregation operation is performed on the weather_data table to create daily report summaries. It contains device_id (String), avg_value (Decimal), max_value (Decimal), min_value (Decimal), and report_date (Date).
NOTE: 

Each of the above tables has an Auto-incremented integer column named id as the Primary Key.
You would notice that device_id finds an entry as a column in each of the above tables
It is natural to expect a Foreign Key relationship between weather_data and devices, and daily_report and devices.
Also, we would expect that the id field would be the primary key, and a dependent foreign key of the related table would refer to id. This is the preferred, and recommended scenario - and is also explained in detail in the lecture videos.
However, in our setup, we have shown a foreign key relationship using the device_id field, since introducing a dependency using the id field would increase the code complexity
 

src/setup.py: This program populates the initial data.
First, it drops the database to get rid of any existing data so that it can start afresh.
 

Then it creates a new database called weather_db
 

Reads the device information from config/devices.csv and the connection information from the config/db.json file, and populates the devices table
Five temperature and five humidity sensors are created in the previous step. For weather data, this creates entries for each device in the weather_data table. It creates a data entry for each hour from 1st-5th December, for each device. The temperature and humidity values are randomly generated from a specific range.
 

src/database.py: This file hosts the Database class which provides base access to the MySQL database. It reads the connection information from the config/db.json file. It provides functionality for connecting, fetching, and inserting a document.
 

src/model.py: This file hosts DeviceModel, WeatherDataModel, and DailyReportModel classes.
DeviceModel: Provides functionality for finding a device by device_id. It also supports insertion which ensures that device id remains unique.
 

WeatherDataModel: Provides functionality for finding a data point by device_id and timestamp combination, or by an auto-generated id column by MySQL. It also supports insertion which ensures that data from the same device and the same timestamp is not duplicated.
 

DailyReportModel: Provides functionality to find device summary information (on a daily basis) by matching device_id and date, or a range of dates (by providing from_date and to_date). It supports an insertion operation that follows the aggregation of data from the WeatherDataModel.
 

src/main.py: Here, you need to add the functions required for the various problems. Initially, it contains examples of how to connect and use the various models to store and retrieve data.
 

docs/C01-W01-04-Project-A-Prep-Material.ipynb: Contains documentation for various programming tasks that are helpful in the program.
 

docs/MySQL-Download-Install-Steps.pdf: Contains pointers to install both MySQL and MySQL Workbench. Workbench is a GUI that can help see and manipulate the various tables and their data.
 

  

Problem Statement
The codebase provided along with the problem statement is incomplete. The source code in the file src/model.py has gaps in it at certain places, and thus will not produce the result desired in src/main.py.

 

As part of the project, you are required to fill in these gaps with Python code that makes sure the relevant code demonstrates what is required of it. The corresponding client code invoked in src/main.py is complete, and will complete the picture.

 

The problem statement consists of the following steps:

 

(Easy) 
Add the functionality to query the weather_data table. You need to support a query to retrieve multiple table entries stored for a specific device id.
Add the functionality to query the weather_data table. You need to support a query that takes a device id and a timestamp as query parameters, and retrieves the desired document, if present, from this table.
Add the functionality to insert a single row into the weather_data table.
 

(Medium) Add reporting support for device data.  There can be multiple data values inserted in each day for every device. We need to aggregate those to give an overall view for each day, per device.

We have provided a  data model for the daily_reports table. This has support for storing daily aggregated data (average, minimum, maximum) for each device.

 

A data aggregator function has been provided, which takes existing data from the weather_data table and adds the aggregated data in the daily_reports table. It goes over all the records of weather_data and aggregate per device per day. 

 

Normally, this would happen periodically on new data, but here, we mimic it with a bulk aggregation function in this project.

 

The client code that invokes this functionality is already present in src/main.py, which is in working order - and will complete the picture.

 

Complete the implementation of the data retrieval function that takes a device id and a particular day, and returns average, minimum and maximum data values for that day, fetching data from the daily_reports table.
 

Complete the implementation of the data retrieval function that takes a device id and a range of days, and returns average, minimum and maximum data values for each day in the given range, fetching data from the daily_reports table.