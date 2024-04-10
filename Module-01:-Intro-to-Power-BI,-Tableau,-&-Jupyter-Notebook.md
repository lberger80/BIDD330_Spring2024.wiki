Name: Lora Berger  
Date: 2024-04-09  
Course: BIDD330  
Assignment: 01  
[BIDD330 HW1 LBerger Power BI Dashboard](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/25e956b5-6019-452a-b339-b43d57737c06/ReportSection?experience=power-bi) 


# Creating Power BI Dashboard  

## Introduction  
This manual describes the steps taken to build out the Power BI dashboard that is connecting to the Black_Unemployment database located in the UW Azure SQL Server.  

## Review the Source Database  
The first step is to review the source database in SQL Server Management Server that will be used for our Power BI dashboard.  For this project we connected to the UW Azure SQL server (uwc-studentsql.continuum.uw.edu\uwcbiddsql) using our individual logins provided to us. (Figure 1)  
 
![Figure 1: Connection screen in SQL Server Management Studio](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module1/Images/Connect%20to%20UW%20Azure%20SQL%20Server.png)  
_Figure 1: Connection screen in SSMS_  

 
Once connected, we navigate to the Black_Unemployment database and can see multiple dimension, fact, and raw data tables.  There is also a view created for the Fact Covid table that we will use for our dashboard. (Figure 2)  
![Figure 2: SSMS Object Explorer showing Black_Unemployment Database structure](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module1/Images/SSMS%20Object%20Explorer.png)  
_Figure 2: SSMS Object Explorer showing Black_Unemployment Database structure_  
 
## Connect to the Database in Power BI  
Now that we have identified our source data, we will import this data into a Power BI desktop file.  Once the file has been opened, click on get data and choose Azure SQL database. (Figure 3)  
 
![Figure 3: Get Data](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module1/Images/PowerBI_GetData.png)  
_Figure 3: Get Data_  
 
This will open a page that you will put in the server address and the name of the database. You will want to choose import data as direct query will not allow you to fully utilize the power of the application. If you have never connected before you will also need to type in your server credentials.  
 
Once connected you will be presented with a page showing all tables in the database.  You will check the tables that will be used for the dashboard and then click load. (Figure 4)  
 
![Figure 4: Navigator page of get data](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module1/Images/PowerBI_ChooseTables.png) 
_Figure 4: Navigator page of get data_ 
 
## Identify Relationships in Power BI Data Model 
We will now move to the model view and build out the relationships between the tables.  These relationships will be (Figure 5): 
* FactCovid (Country_Region) to DimCountry (Country)
* FactCovid (Updated) to DimDate (TheDate)
* FactUnemployment (Filed week ended) to DimDate (TheDate)
* FactUnemployment (State) to DimStates (State) 
 
![Figure 5: Manage Relationships screen](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module1/Images/Manage%20Relationships.png)  
_Figure 5: Manage Relationships screen_ 
 
## Create Project Measures 
The next step is to build the measures or calculations that will be used to build out the charts and dashboard.  These measures will aggregate the data in our model in a way that will be useful to see what is happening and analyze any trending.  
 
These measures are built out using the DAX language.  Here are the measures created:  
    
    '
    Dim Country Total Row Count = 
    VAR total = CALCULATE(COUNTROWS(DimCountry)) 
    RETURN IF( total = BLANK(),0,total)
    
    Dim Date Total Count Of Month = 
    VAR _start = STARTOFYEAR( FactCovid[Updated]) -1
    VAR _end = ENDOFMONTH( FactCovid[Updated])
    VAR MonthCount = DATEDIFF( _start, _end, MONTH ) + 1
    RETURN IF (MonthCount = BLANK(),0,MonthCount)
    
    Dim Date Total Row Count = 
    VAR dimdaterow = COUNTROWS(DimDate)
    RETURN dimdaterow
    
    Dim State States Count = 
    VAR statecount = CALCULATE(COUNT(DimStates[State]))
    RETURN statecount 
    
    Dim State Total Row Count = 
    VAR total = CALCULATE(COUNTROWS(DimStates))
    RETURN IF( total = BLANK(),0,total)
    
    Fact Covid Country Count = 
    VAR countCountry = CALCULATE(COUNT(FactCovid[Country_Region]))
    RETURN IF(countCountry = BLANK(),0,countCountry)
    
    Fact Covid Country Distinct Count = 
    VAR countCountry = CALCULATE(DISTINCTCOUNT(FactCovid[Country_Region]))
    RETURN IF(countCountry = BLANK(),0,countCountry)
    
    Fact Covid States Distinct Count = 
    VAR statecount = CALCULATE(DISTINCTCOUNT(DimStates[State]))
    RETURN statecount
    
    Fact Covid Total Row Count = 
    VAR binngRow = COUNTROWS(FactCovid)
    RETURN binngRow
    
    Fact Unemployment Total Row Count = 
    VAR unemploymentcount =
        COUNTROWS (
            FILTER (
            FactCovid, --when there is a match from this table
            CONTAINS ( FactUnemployment, [State], FactCovid[Admin_Region_1] ) --otherwizard return 0
            )
        )
    RETURN
        IF(unemploymentcount = BLANK(),0,unemploymentcount)
    
    Total Row Count of Entry Dashboard = 
    VAR totalrowcount = CALCULATE(
        [Fact Covid Total Row Count]
        +[Fact Unemployment Total Row Count]
        +[Dim Date Total Row Count]
        +[Dim State Total Row Count]
        +[Dim Country Total Row Count]
    )
    RETURN totalrowcount
    ` 
 
## Build Visualizations 
The visualizations we built for this dashboard include a donut chart, some cards to call  out specific KPIs, and some slicers to filter the data.  (Figure 6) 
 
![Figure 6: Completed dashboard visualizations](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module1/Images/Visualizations.png) 
_Figure 6: Completed dashboard visualizations_ 
 
## Publish Dashboard 
Once the dashboard has been completed, the next step is to upload or publish the dashboard to the Power BI service.  This allows us to share with others the completed dashboard.  You click on the Publish tool and then choose the workspace as your destination.  (Figure 7) 
 
![Figure 7: Publish dashboard](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module1/Images/Publish.png) 
_Figure 7: Publish dashboard_ 
 
Once the dashboard has been published we have the URL necessary to share the dashboard with others.  The completed dashboard URL is: 
[BIDD330 HW1 LBerger](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/25e956b5-6019-452a-b339-b43d57737c06/ReportSection?experience=power-bi) 
 
## Summary 
In this manual we walked through the steps from getting the source data through to the publishing of the completed Power BI dashboard.  