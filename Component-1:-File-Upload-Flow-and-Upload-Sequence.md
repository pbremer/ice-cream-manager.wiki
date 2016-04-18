###Index
* [Section 1: Data validation and storage](#Section-1:-Data-validation-and-storage)
    * [Component 1.1 Initial File Upload](#Component-1.1-Initial-File-Upload)
    * [Component 1.2 Data Saving and initial transfer](#Component-1.2-Data-Saving-and-initial-transfer)
    * [Component 1.3 Validation of Mapper Objects](#Component-1.3-Validation-of-Mapper-Objects)
    * [Component 1.4 Transfer to Entity Objects and Storage](#Component-1.4-Transfer-to-Entity-Objects-and-Storage)

***
***
#Component 1: File Upload Flow and Upload Sequence

##Component 1.1 File Upload Sequence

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

##Component 1.2 File Upload Flow

###Actors within System: 
 * **Application Server**: This is the "brains" of the application, here most work outside of storing data is handled. Such as CRUD operations, data extrapolation, and communication between the front end and back end. Uses the Java programming language
 * **Database Server**: The main storage repository for the ICM application. Here is where all data tables are kept and where data is persisted. Uses the SQL database query language
 * **GUI**: The graphical user interface will directly interact with the user (manager). Here is where all input begins and all output ends. Uses HTML markup language as well as related Bootstraps. **See Component 2 for more Information**

***

###Component 1.2.1 Initial File Upload
####Algorithm: 
Involves: User, Application Server, Database Server, GUI
![1.1 Diagrams](http://i.imgur.com/dwWBIdH.png)

 3. Very brief check done by Application Server, checks file name, not file interior/header/trailer

 5. Database updates flags for each file type based on uploaded file.
    * ready:start point for program to re-start the file upload sequence due to server downtime or restarted application
    * waiting:file is in sequence and is uploaded, waiting for batch job for persistence
    * processed:file has been read and persisted, allows for edit files of this type to be uploaded
    * invalid:file not allowed for upload for current sequence

 6. Entire file is deleted and removed from program

####Test Plan:

####Screenshots:

[Back to top](#index)

***

###Component 1.2.2 Data Saving and initial transfer
####Algorithm: 
Involves: Application Server, Database Server, Local Hard Drive
![](http://i.imgur.com/D42V2og.png)

####Test Plan

####ScreenShots
[Back to top](#index)

***

###Component 1.2.3 Validation of Mapper Objects
####Algorithm: 
Involves: Application Server
![](http://i.imgur.com/YPIm6M3.png)

###Test Plan

####ScreenShots

[Back to top](#index)

###Component 1.2.4 Transfer to Entity Objects and Storage
####Algorithm: 
Involves: Application Server, Database Server
![](http://i.imgur.com/1tCuxXc.png)

 4. See 1.2.1 for Flag types description

####Test Plan

####ScreenShots

[Back to top](#index)

***

##Component 1.7 GUI Description and Functionality

###1.7.1 Dashboard Menu

**Function:** Take in user supplied Entity type and Entity ID of type specified. Takes in two date, one being the start limit and the other being the end limit for the range of dates between them. There will be two sets of these type of entry fields. One displaying the groupings of Truck, Route and Drivers for each day in the range of days requested and the other displaying the graphical relationships of Money and Time (Lines for Profit, Cost and Sales) and another graph showing the relationship of aggregate Amount sold for each item related to the selected entity for that range of dates selected

![](http://i.imgur.com/sgIUSMB.png)

1. Drop down menu which give user option of what type of entity (Truck, Route or Driver) they want to see data for

2. Drop down menu dependant on (1), given a list of available ID numbers in the application of the entity type selected in (1) 

3. Calendar menu to select the start date for a range of dates

4. Calendar menu to select the end date for a range of dates

5. One click button that will export the currently selected graphics which were selected based on fields (1),(2),(3) and (4)

6. Displays graphics of data selected in fields (1),(2),(3) and (4)

7. Displays a line graph showing the relationship between days and Money, three lines exist on it, (Profit, Costs and Sales; all in dollars) 

8. Displays a bar graph of the relationship between each good type sold in the selected range of dates and the amount sold of each 

9. One click button which displays related groupings of Routes, Trucks and Drivers to selected fields in the range of dates selected

10. Data column on Truck,Route,Driver relationship table, contains the date for that specific grouping in the range of dates selected.

11. Data column on Truck,Route,Driver relationship table, contains the truck ID for that specific grouping in the range of dates selected.

12. Data column on Truck,Route,Driver relationship table, contains the driver ID for that specific grouping in the range of dates selected.

13. Data column on Truck,Route,Driver relationship table, contains the Route ID for that specific grouping in the range of dates selected.

14. Data column on Truck,Route,Driver relationship table, contains the City labels that make up the route in the same row for that specific grouping in the range of dates selected.

###1.7.2 Inventory Alter Menu

**Function:** This menu is where the User will alter the default inventory levels of the current possible trucks in the application. 

**Description:** The menu will consist of X number of columns equal to the number of possible Trucks in the application at that time. Within each Truck column will be a list of the items in its default inventory and the amount it should be filled to for each Sales day. **MAX NUMBER OF ROWS For EACH TRUCK IS 10**

![](http://i.imgur.com/Eun9Zas.png)

1. Single press button which will update the entire list of possible trucks in the application to the amounts sent in this menu

2. Header for each truck column distinguished by each Truck's unique ID from the Truck Upload file.

3. Each item row will have a drop down menu of all possible item's IDs in the warehouse to choose from. The chosen item is the chosen item for that spot in that Truck's default inventory for each Sales Day. 

4. Corresponding to its neighboring Item ID to the left, the Amount will be a text field storing the desired number of the corresponding item to be loaded into the Truck for each Sales day.

5. Single click button which will update the default inventory of only the Truck whose column it is a part of.


###1.7.3 File Upload Menu

**Function:** This menu will be where the User will select the file for upload from their computer

**Description:** User will select a file from their computer to upload with one menu and execute the upload with the nearby upload button.

![](http://i.imgur.com/U6C4LsM.png)

1. A menu which will prompt the user to select the file path on their current computer's Local hard drive from which to upload the file

2. Single click button which executes the File Upload and verification process (Components 1.1,1.2,1.3,1.4)

###1.7.4 Inventory 

**Function:** This menu will list the overall levels of items in the Warehouse and the selected truck (during 'Not sales day')

**Description:** Displays two tables at a time. One is for the overall Warehouse inventory at the time of opening the application. The second is selected from the list of possible trucks stored in the application and their current inventory levels. **THIS CANNOT BE DONE DURING A SALES DAY**

![](http://i.imgur.com/Or4agSR.png)

1. Table column displays each item's ID number (from Update Inventory input file)

2. Table column displays the current quantity of each item (from Update Inventory input file)

3. Table column displays the price for each item (from Update Inventory input file)

4. Table column displays the related description of each item (from Update Inventory input file)

5. Drop down menu to select which Truck inventory the User wishes to look at from the list of possible trucks stored in the application

6. Corresponding table for the selected Truck from #5, same column descriptions as #1,2,3,4 for this component, however these are received from the Truck Instance class with the most current date