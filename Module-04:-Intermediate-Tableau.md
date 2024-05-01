Name: Lora Berger  
Date: 2024-04-28  
Course: BIDD330  
Assignment: 04  
 
# Intermediate Tableau 
## Introduction 
 
In this week’s assignment we have expanded our week two beginner Tableau dashboard to incorporate different types of data extracts as data sources and to create charts using table calculations and level of detail calculations. 
 
## Tableau Data Extracts 
Tableau data extracts are optimized snapshots of data from a connected data source, stored locally within a Tableau workbook or on Tableau Server. Extracts improve performance by reducing the need for real-time querying of the original data source and enabling offline access to data. They can be refreshed manually or scheduled to update automatically, ensuring that the data remains current for analysis and visualization.  
 
### Physical Extract 
A physical extract in Tableau is a snapshot of data from a data source that is stored locally within a Tableau workbook or on Tableau Server. Unlike live connections to data sources, where Tableau queries the data source in real-time, a physical extract brings a copy of each table in the model into Tableau's proprietary data engine called Hyper.  
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module4/Images/PhysicalExtract_ExtractData.png)
 
### Logical Extract 
A logical extract is a type of extract that allows you to create a subset of your data based on specific conditions or criteria. It pulls together the tables that you have joined in the physical layer to create one table that is then stored as the extract.  
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module4/Images/LogicalExtract_datamodel.png)
 
### Relationship Extract 
In Tableau, joins physically combine data from different tables based on common fields, while relationships establish logical connections between tables without merging their data. Relationships offer greater flexibility, allowing for independent control of data granularity, improved performance, and simplified data modeling compared to traditional joins.  
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module4/Images/RelationshipExtract.png) 
 
## Table Calculations 
Table Calculations in Tableau are computations that are performed on the data that is already in the view. They allow you to compute values based on the results of other calculations, aggregations, or even the raw data displayed in the visualization. Table calculations are powerful because they enable you to perform complex analyses and create insightful visualizations.  
  
## Level of Detail Calculations
Tableau's Level of Detail (LOD) calculations allow you to control the granularity of your calculations in Tableau. They provide a way to compute aggregations that are not at the level of detail of the visualization. There are three types of LOD expressions in Tableau: 

**Fixed LOD:** This calculation aggregates data at a specified level of detail regardless of the visualization. It ignores the dimensions in the view and computes the expression only for the dimensions specified in the LOD calculation.  
![](https://github.com/lberger80/BIDD330_Spring2024/blob/main/Module4/Images/LOD%20Example.png)  
**Include LOD:** This calculation includes specified dimensions in the computation while leaving others at the level of detail of the visualization. It's useful when you want to include certain dimensions in the calculation but keep others flexible.  

**Exclude LOD:** This calculation excludes specified dimensions from the computation while leaving others at the level of detail of the visualization. It's useful when you want to exclude certain dimensions from the calculation but keep others flexible.  

LOD calculations are helpful in scenarios where you need to perform complex analyses, such as comparing values at different levels of granularity or filtering data based on criteria that aren't directly represented in the visualization. They provide more control and flexibility over how your data is aggregated and analyzed in Tableau.  
 
## Summary  
In summary I learned a lot about how Tableau can either be directed to use joins when connecting to a database or you can use relationships between tables based on Tableau’s data engine.  No matter which type of connections you make, you can pull them into extracts.    
 
When it comes to visualizations, being able to use complex calculations like those that are table based and/or level of detail calculations will only enhance the story you are able to tell from the data.
