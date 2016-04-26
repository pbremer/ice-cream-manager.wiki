###Warning

For testing purposes this application has an altered file upload sequence(due to lack of finishing):

 1. dailyInventory
 2. cityUpload
 3. routeUpload
 4. truckUpload
 5. driverUpload
 6. truckRoute
 7. driverTruck
 8. loadTruck
<During Sales day period>
 9. dailySale
 10. costs


***
***
#Component 1: File Upload Flow and Upload Sequence

##Component 1.1 File Upload Sequence

###Input File Groups

 * **On Demand Files**: These files Do not need to be uploaded for every sales day, their function involves updating the lists of possible truck's, driver's, ice creams etc with which to match together for a sales day. While the majority of this type can be uploaded in any order, a select few cannot, thus care must be taken when uploading these files the same as uploading the next group: daily files.
    * Includes: City Upload file, Route Upload file, Truck Upload file, Load Ice Cream Truck file, Driver Upload file, Route-Price File


 * **Daily Files**: These files are required to be uploaded at the correct times for EVERY sales day. If one is not accounted for on any day, the application will not be able to complete its functionality for that day. These file's responsibility is to take the information supplied by the on-demand files and create the matching of trucks, drivers, routes, etc. for that specific sales day.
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