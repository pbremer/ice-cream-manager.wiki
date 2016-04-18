###Index
* [Component 3: Actual day and Sales day Information Flow and Relationships](#section-3)

##Component 3: Actual day and Sales day Information Flow and Relationships

### 3.1 Sales Day Description:

A sales day in the context of this application is a day in which company trucks are sent out on their matched routes and drivers to sell their loaded inventories along said routes. The metrics which this application's funcationality refers to are the ones gathered from data at the time of a sales day. 

Thus an actual day (24 hours) would have two sections in the context of the ICM application, **Sales Day** and **Not Sales day**. Inside sales day can also then be split into three further parts: **Beginning Sales Day**, **During Sales day** and **End Sales Day**.

The specific hours of a day that create the boundaries between Inside Sales Day and Outside Sales Day are not required knowledge to discuss the flow of a typical sales day. However for clarity is can be useful to think of **Not Sales day** to be "after hours" at the company (between 8:00pm and 6:00 am) and a **Sales Day** to be the working hours of the company. From there the further sectioning of the **Sales day** can be then thought of as:

 * **Beginning Sales Day** : The company is open but the trucks have not yet been sent out
 * **During Sales day** : The trucks are out on their respective routes
 * **End Sales Day**: The trucks are returning with data and sales from the day

****Please note that further descriptions and relationships from the classes and Tables of this application can be found in Section 2 of this wiki****

###3.2 Typical Actual day/Sales day
![](http://i.imgur.com/w4ZGjaE.png)

[Back to top](#index)

***


####3.2.1 Not Sales Day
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


####3.2.2 Beginning Sales Day
![](http://i.imgur.com/YzzcrCf.png)

1.  * Here the possible Trucks, Drivers and Routes are matched together for the current sales day. 
    * Related Files: Truck-Driver file, Truck-Route file

2. Now that the "possible" drivers, trucks and Routes have been matched they are transferred to become the instance version of themselves(see section 2) which will all relate then to the current date when they were matched together. Metrics of the that specific day will them be stored in those Instance type entity files

####Test Plan

####ScreenShots

[Back to top](#index)

***

####3.2.3 End Sales Day
![](http://i.imgur.com/mqBOWPv.png)

1.  * The groupings of Driver, truck and route instance entities now have finished their routes and sales for that day. They now will need to have the manager upload the files containing that information
    * Related files:Costs file,ice cream Truck sales file
2. The files previously mentioned are them added to the database tables of their related Truck, Driver and Route Instance entity types for the that specific sales day date

3. See #2 ^

####Test Plan

####ScreenShots

[Back to top](#index)
