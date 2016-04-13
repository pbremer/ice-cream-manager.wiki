###Index
* [Section 1: Data validation and storage](#Section-1:-Data-validation-and-storage)
    * [Component 1.1 Initial File Upload](#Component-1.1-Initial-File-Upload)
    * [Component 1.2 Data Saving and initial transfer](#Component-1.2-Data-Saving-and-initial-transfer)
    * [Component 1.3 Validation of Mapper Objects](#Component-1.3-Validation-of-Mapper-Objects)
    * [Component 1.4 Transfer to Entity Objects and Storage](#Component-1.4-Transfer-to-Entity-Objects-and-Storage)

***
***

##Actors within System: 
 * Application Server: This is the "brains" of the application, here most work outside of storing data is handled. Such as CRUD operations, data extrapolation, and communication between the front end and back end. Uses the Java programming language
 * Database Server: The main storage repository for the ICM application. Here is where all data tables are kept and where data is persisted. Uses the SQL database query language
 * GUI: The graphical user interface will directly interact with the user (manager). Here is where all input begins and all output ends. Uses HTML markup language as well as related Bootstraps.


#Part A: Data validation and storage

##Component 1.1 Initial File Upload
###Algorithm: 
Involves: User, Application Server, Database Server, GUI
![1.1 Diagrams](http://i.imgur.com/dwWBIdH.png)

1.1.3: Very brief check done by Application Server, checks file name, not file interior/header/trailer

1.1.5: Database updates flags for each file type based on uploaded file.
* ready:start point for program to re-start the file upload sequence due to server downtime or restarted application
* waiting:file is in sequence and is uploaded, waiting for batch job for persistence
* processed:file has been read and persisted, allows for edit files of this type to be uploaded
* invalid:file not allowed for upload for current sequence

1.1.6: Entire file is deleted and removed from program
###Test Plan:

###Screenshots:

[Back to top](#index)

***

##Component 1.2 Data Saving and initial transfer
###Algorithm: 
Involves: Application Server, Database Server, Local Hard Drive
![](http://i.imgur.com/D42V2og.png)

###Test Plan

###ScreenShots
[Back to top](#index)

***

##Component 1.3 Validation of Mapper Objects
###Algorithm: 
Involves: Application Server
![](http://i.imgur.com/YPIm6M3.png)

###Test Plan

###ScreenShots

[Back to top](#index)

##Component 1.4 Transfer to Entity Objects and Storage
###Algorithm: 
Involves: Application Server, Database Server
![](http://i.imgur.com/1tCuxXc.png)

1.4.4: See 1.1.5 for Flag types description

###Test Plan

###ScreenShots

[Back to top](#index)

***

#Part B: Data Organization during Sales day

##Component 1.5 File Upload Sequence

###Input File Groups

 * *On Demand Files*: These files Do not need to be uploaded for every sales day, their function involves updating the lists of possible truck's, driver's, ice creams etc with which to match together for a sales day. While the majority of this type can be uploaded in any order, a select few cannot, thus care must be taken when uploading these files the same as uploading the next group: daily files.
    * Includes: City Upload file, Route Upload file, Truck Upload file, Load Ice Cream Truck file, Driver Upload file, Route-Price File


 * *Daily Files*: These files are required to be uploaded at the correct times for EVERY sales day. If one is not accounted for on any day, the application will not be able to complete its functionality for that day. These file's responsibility is to take the information supplied by the on-demand files and create the matching of trucks, drivers, routes, etc. for that specific sales day.
   * It should also be noted that Daily files are split further into two groupings: End day files, and Begin day files. As the names imply, end day files are only uploaded at the end of a sales day after trucks have returned from selling; begin day files are only uploaded just before the start of a sales day **the sales day cannot start without begin day files being uploaded(besides Inventory Update)**
   * Includes: Driver-Truck file(begin), Costs file(end), Truck-Route file(begin), Ice cream Truck sales file(end), Inventory Update file(begin/end)

###On Demand Files Upload Flow Chart
![](http://i.imgur.com/iIeavVt.png)

###Daily Files Upload Flow Chart
![](http://i.imgur.com/FRLtQwb.png)

[Back to top](#index)

***


##Component 1.6 Actual day and Sales day Information Flow and Relationships

### 1.6.1 Sales Day Description:

A sales day in the context of this application is a day in which company trucks are sent out on their matched routes and drivers to sell their loaded inventories along said routes. The metrics which this application's funcationality refers to are the ones gathered from data at the time of a sales day. 

Thus an actual day (24 hours) would have two sections in the context of the ICM application, **Sales Day** and **Not Sales day**. Inside sales day can also then be split into three further parts: **Beginning Sales Day**, **During Sales day** and **End Sales Day**.

The specific hours of a day that create the boundaries between Inside Sales Day and Outside Sales Day are not required knowledge to discuss the flow of a typical sales day. However for clarity is can be useful to think of **Not Sales day** to be "after hours" at the company (between 8:00pm and 6:00 am) and a **Sales Day** to be the working hours of the company. From there the further sectioning of the **Sales day** can be then thought of as:

 * **Beginning Sales Day** : The company is open but the trucks have not yet been sent out
 * **During Sales day** : The trucks are out on their respective routes
 * **End Sales Day**: The trucks are returning with data and sales from the day

****Please note that further descriptions and relationships from the classes and Tables of this application can be found in Section 2 of this wiki****

###1.6.2 Typical Actual day/Sales day
![](http://i.imgur.com/w4ZGjaE.png)

[Back to top](#index)

***

####1.6.2.1 Not Sales Day
![](http://i.imgur.com/Q1KMSMi.png)

1. Possible Cites are stored as On-demand Entities, Used to as storage for the building blocks of a route: a Zone

2. Route-Price modifier is data from the Route-Price file which alters the default pricing of ice creams based on the route they will be sold on

3. Possible zones are stored On-demand Entities which are stored as a list in a City Entity. Used as the building blocks of a route.

4. The default inventories of each truck. Defined by the Load Ice Cream Truck Inventory file, they define how much of what types of ice creams are going to be loaded on each truck for each day

5. The list of possible drivers to be matched with a Route and a Truck. Defined and updated from the Drivers file. In this form stored as a On-demand Entity.

6. The list of possible Routes to be matched with a Driver and a Truck. Defined from the Route file which uses possible zones to create the route. In this form stored as a On-demand Entity.

7. The list of possible Trucks to be matched with a Route and a Driver. Defined and updated from the Truck file. In this form stored as a On-demand Entity.

####Test Plan

####ScreenShots

[Back to top](#index)

***


####1.6.2.2 Beginning Sales Day
![](http://i.imgur.com/YzzcrCf.png)

1.  * Here the possible Trucks, Drivers and Routes are matched together for the current sales day. 
    * Related Files: Truck-Driver file, Truck-Route file

2. Now that the "possible" drivers, trucks and Routes have been matched they are transferred to become the instance version of themselves(see section 2) which will all relate then to the current date when they were matched together. Metrics of the that specific day will them be stored in those Instance type entity files

####Test Plan

####ScreenShots

[Back to top](#index)

***

####1.6.2.3 End Sales Day
![](http://i.imgur.com/mqBOWPv.png)

1.  * The groupings of Driver, truck and route instance entities now have finished their routes and sales for that day. They now will need to have the manager upload the files containing that information
    * Related files:Costs file,ice cream Truck sales file
2. The files previously mentioned are them added to the database tables of their related Truck, Driver and Route Instance entity types for the that specific sales day date

3. See #2 ^

####Test Plan

####ScreenShots

[Back to top](#index)

***

##Component 1.7 GUI Description and Functionality

###1.7.1 Dashboard Menu

**Function:** This menu is the where the User will spend the most time in the application. Here they will view visualized metrics of the Trucks, Drivers and Routes during specified periods of time.

![](http://i.imgur.com/7DHI11N.png)

 1. 

 2. 

 3. 

 4. 

 5. 

###1.7.2 Inventory Alter Menu

**Function:** This menu is where the User will alter the default inventory levels of the current possible trucks in the application. 

![](http://i.imgur.com/Eun9Zas.png)

 1. 

 2. 

 3. 

 4. 

 5. 

###1.7.3 File Upload Menu

**Function:** This menu will be where the User will select the file for upload from their computer

![](http://i.imgur.com/U6C4LsM.png)

 1. 

 2. 

###1.7.4 Inventory 

**Function:** This menu will list the overall levels of items in the Warehouse and the selected truck (during 'Not sales day')

![](http://i.imgur.com/Or4agSR.png)

 1. 

 2. 

 3. 

 4. 

 5. 

 6. 
