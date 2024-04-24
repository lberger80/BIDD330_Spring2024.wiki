Name: Lora Berger  
Date: 2024-04-23  
Course: BIDD330  
Assignment: 03  
 
# Intro to Jupyter Notebook 
## Introduction 
This week we got our introduction to Jupyter notebook, a web-based tool widely used by data scientists to do collaborative research, data analysis, and exploration.  It allows the use of code, in our case Python, to connect to different data sources like SQL server and do data manipulation and cleaning.  To make our journey into Jupyter notebook more interesting, we imported some data sets into our local SQL server instances and then extracted a backup of the database that we imported into the class SQL server on Azure. This document will go over all that was learned and completed for this week’s assignment. 
 
## Importing Data into SQL Server 
### Import CSV Files to Database 
The first step was to import two csv files into our local SQL server.  Those two files were bing_covid-19_data.csv and Unemployment.csv.  Both files contained the raw data that we would use to build our data warehouse fact and dim tables.  

To import files into SQL server the first step is to right-click on the database that will be the destination for the files, in this case Purple_Lora.  In the drop-down menu, choose Task, then choose Import Data. 
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/Import_csv.png) 
 
The SQL Server Import and Export Wizard will pop up on screen.  Since our file is a csv file the data source choice will be Flat File Source.  Leave everything else default and click Next until you reach the Choose a Destination screen. 
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/ImportCSV_ChooseDataSource.png) 
 
From here we will be connecting back to our local server using the Microsoft OLE DB Driver for SQL Server.  Choose that driver in the destination drop down then click on properties.  In the Data Link Properties on the Connection tab we will type in localhost and change the option for number two to Windows Authentication.  In number three we choose our database that we want to import our file to then click OK.   
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/ImportCSV_ChooseDestination.png) 
 
From here it will start the import process and will show a successful message once completed.  The process will be done a second time for the second file.  
 
Once both files are loaded, I renamed them to include the word “Raw_” as a prefix for the table to indicate this is the original data.
 
### Create Backup of Database and Load to Class Server in Cloud 
The next step was to create a BACPAC file of my database that will be used to transfer my database, both schema and data, to the class server.  A BACPAC file is a zip-compressed archive that contains the entirety of the database.  They are used for backup and archiving, migrations, and to facilitate collaboration by being able to share databases between people and teams.  
 
The first step is to once again right-click on the database to be moved, click on Tasks, but this time choose Export Data-tier Application from the menu.  This will bring up the Export Data-tier Application. 
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/ExportDatabase.png) 
 
Click next and the next page is the Export settings.  Here we choose to save to local disk, specifically the C:\Data folder, and named the file the same as the database.  
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/ExportDatabase_ChooseFileLocation.png) 
 
Leave the rest default and click next to get to a summary page.  Click next and it will start the export process.  This process may take some time but will give you a successful message once completed.  
  
The next part of this transfer is to connect to the class SQL server on the cloud.  Once connected in SSMS, right-click on the database folder and choose Import Data-tier Application.  
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/ImportDatabase.png) 
 
Like the export screens, you will get an initial introduction page.  Click next and in import settings choose to import from local disk and browse to the BACPAC file we just created.  
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/ImportDatabase_ChooseFile.png) 
 
Once you click next you will go to the database settings screen.  Here you can rename your database if you choose but it will default to the name of the BACPAC file.  Click next to get to the summary page and next again to start the import process.  Just like before, this may take some time but once completed you will get an operation successful message.   
 
### Creating Data Warehouse Tables 
Now that our database is imported and available in the class server, we need to create our fact and dim tables that we will use for the data analysis and connection with Jupyter Notebook.  To accomplish this, four stored procedures were created to extract, transform, and load the data from our raw tables to newly created data warehouse tables.  These four stored procedures were for the FactCovid table, FactUnemployment table, DimState table, and DimDates table.   
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/StoredProcedures.png) 
 
Once the stored procedures are executed, the completed tables are available to us to use in the next stage of the assignment. 
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/CompletedDWTables.png) 
 
## Python and Jupyter Notebook 
To open Jupyter notebook you must go through the command prompt.  This will start the Kernel and launch the web application.  From here I can open or create a new notebook.  
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/JupyterNotebook.png) 
 
Jupyter notebook gives you the ability to segment code in cells as well as use those cells for notes or explanations using markdown code.  This is very helpful since you can see the results of your code just underneath that cell if you have any visual results.  My first cell of python code was to open the connection to the class SQL server.  Once opened, I did an initial query of the FactUnemployment table and printed the results. 
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/JupyterSQLConnection.png) 
 
I then tested the ability to install package libraries from directly within the notebook using a Jupyter magic command.  
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/JupyterMagicCommand.png) 
 
I then also queried the FactCovid table to ensure that was connecting as well.  The next step was to query the fact tables and put the results into a Pandas dataframe which allows us to use the data for all sorts of different analysis and manipulation for cleansing.  
 
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module3/Images/PandasDataframe.png) 
 
## Jupyter Notebook Final Ideas 
If I was to choose to use Jupiter notebook for the final project I would try and use it for the full ETL process after the import of the raw data to the SQL Server. I think trying to use Python to create the stored procedures and then running those stored procedures for all the fact and dim tables would be quite a challenge. I would also research more into building charts using Python, specifically matplotlib, as I've only just slightly touched on that package. 
 
## Databricks 
I do not have any exposure to Databricks and don’t know much about it beyond the general knowledge of it being an open analytics platform used for large data manipulation.  I would like to have gone over it a bit more and had done a demonstration of its capabilities.  I believe it is well within the scope of our certificate since it is another tool that can be utilized to perform ETLs. 
 
## Summary 
In summary, the above documents what I did to complete this assignment and the learnings I gained from the experience.

