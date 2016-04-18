###Index
* [Section 2: Entity Classes](#Section-2:-Entity-Classes)
    * [Component 2.1 City](Component-2.1-City)
    * [Component 2.2 Route/Route Instance](#Component-2.2-Route/Route-Instance)
    * [Component 2.3 Truck/Truck Instance](#Component-2.3-Truck/Truck-Instance)
    * [Component 2.4 Zone](#Component-2.4-Zone)
    * [Component 2.5 Entity Support](#Component-2.5-Entity-Support)
    * [Component 2.6 IceCream/IceCream Instance](#Component-2.6-IceCream/IceCream-Instance)
    * [Component 2.7 InputFileMetaData](#Component-2.7-InputFileMetaData)
    * [Component 2.8 Driver/Driver Instance](#Component-2.8-Driver/Driver-Instance)
    * [Component 2.9 Inventory](#Component-2.9-Inventory)
    * [Component 2.10 InventoryLoss](#Component-2.10-InventoryLoss)

***

#Section A: Entity Classes

##Types of Entity Classes:
 * **On-Demand Entity Classes** : classes of this type are used as storage for the entities involved in the sales day (like a Truck, Driver or Route). They serve be where the Instance version of them is taken from. To illustrate, a Driver object is unique and only one is needed for each actual driver the company has at that time. It is not used to record the daily functioning of that driver, only the static information from the related input file. These types of classes are updated from the On-demand files.
    * Includes: City,Driver,IceCream,Route,Truck,Zone


 * **Instance Entity Classes** : classes of this type are used to record the daily information accumulated for each ON-demand entity class every sales day as well as the actual date it occurred on. Every ON-demand class has a corresponding instance class associated with it. Daily files like Truck-Driver and Truck-Route match together instances of this class type, not the On-demand class type.

    * Includes: BeginDayInventory,DriverInstance,EndDayInventory,IceCreamInstance,Inventory,InventoryLoss,RouteInstance,Truck Instance 

 * **Support Entity Classes** : classes of this type are parent classes to the other types of entity classes, they house stores for dates for the day an instance entity type is storing information for and when data in ON-demand types are being updated and created.
    * Includes: ActivatableEntitySupport,EntitySupport,InputFileMetaData,InstanceEntitySupport

##Component 2.1 ActivatableEntitySupport
Data Stored/Description: Stores Boolean value on whether it is active in its child class

Interacts with: N/A

Extends from: EntitySupport

Extends to: City,Driver,IceCream,Route,Truck,Zone

Corresponding ______:
* Database Table:N/A
* Flat file class:N/A
* Repository interface:N/A

[Back to top](#index)

##Component 2.2 BeginDayInventory
Data Stored/Description: Stores Inventory levels in Trucks at beginning of a salesday

Interacts with: TruckInstance

Extends from: Inventory

Extends to: None


Corresponding ______:
* Database Table: BEGIN_DAY_INVENTORY
* Flat file class: None
* Repository interface: BeginDayInventoryRepository

[Back to top](#index)

##Component 2.3 City
Data Stored/Description: Contains information on a City, 
 * City name
 * List of Zones that make up city

Interacts with: Zone class

Extends from: ActivatableEntitySupport

Extends to: None

Corresponding ______:
* Database Table: CITY
* Flat file class: CityFlatFileContainer
* Repository interface: CityRepository

[Back to top](#index)

##Component 2.4 Driver
Data Stored/Description:
 * Driver ID
 * List of all corresponding DriverInstance's(key = day of DriverInstance)

Interacts with: DriverInstance

Extends from: ActivatableEntitySupport

Extends to: None

Corresponding ______:
* Database Table: DRIVER
* Flat file class: DriverFlatFileContainer
* Repository interface: DriverRepository

[Back to top](#index)

##Component 2.5 Driver Instance
Data Stored/Description: 
 * Stores an instance of a driver defined in a Driver class related by stored ID. 
 * Stores associated (i.e. Same sales day) TruckInstance 
 * Stores hours worked during associated sales day
 * Stores Wage for associated sales day
Interacts with: Driver, TruckInstance

Extends from: InstanceEntitySupport 

Extends to: None


Corresponding ***:
* Database Table: DRIVER_INSTANCE
* Flat file class: None
* Repository interface: DriverInstanceRepository

[Back to top](#index)

##Component 2.6 EndDayInventory
Data Stored/Description:
 * Auto generated unique ID numeral
 * Used a further sectioning of the daily inventory values for each Truck instance, extremely similar to BeginDayInventory

Interacts with: TruckInstance

Extends from: Inventory

Extends to: None

Corresponding ***:
* Database Table: END_DAY_INVENTORY
* Flat file class: None
* Repository interface: EndDayInventoryRepository

[Back to top](#index)

##Component 2.7 EntitySupport
Data Stored/Description:
 * Super class for non-instance Entity objects
 * Stores date of when created
 * Stores date of when last modified
 * Stores version number
Interacts with: None

Extends from: None

Extends to: ActivatableEntitySupport

Corresponding _____:
* Database Table: None
* Flat file class: None
* Repository interface: None

[Back to top](#index)

##Component 2.8 IceCream
Data Stored/Description:
 * Stores the name of an ice cream type
 * Stores a list of associated IceCreamInstance's of this type of Icecream
 * Stores current Supplier Price of the type of Icecream

Interacts with: IceCreamInstance

Extends from: ActivatableEntitySupport

Extends to: None

Corresponding _____:
* Database Table: ICE_CREAM
* Flat file class: ???Update Inventory flat file???
* Repository interface: IceCreamRepository

[Back to top](#index)

##Component 2.9 IceCreamInstance
Data Stored/Description:
 * Generated ID number for each Instance of IceCreamInstance
 * ??? Stored Supplier price ???
 * Stores associated IceCream object for name data

Interacts with: IceCream

Extends from: InstanceEntitySupport

Extends to: None

Corresponding _____:
* Database Table: ICE_CREAM_INSTANCE
* Flat file class: None
* Repository interface: IceCreamInstanceRepository

[Back to top](#index)

##Component 2.10 InputFileMetaData
Data Stored/Description:
 * Enumerated data type: FileType; Stores what type of input file MetaData is being stored in each instance
    *Can be: ROUTE, TRUCK, CITY, INVENTORY, TRUCK_ROUTE, DRIVER_TRUCK, ROUTE_PRICE
 * Enumerated data type: Status; Stores database flag value (see Component #1, 1.1 for possible values) for corresponding value
 * Stores input file size (long)
 * Store a byte map of file contents
 * Stores file name (String)
 * Stores file Sequence number (integer)
 * ??? Stores date of possible sales day corressponding with input file ??? 
 * ??? Stores amount of data in file (integer) ??? [number of lines, number of bytes?]
 * Stores amount of data *parsed* (integer)

Interacts with: Flat File objects and corresponding Input files

Extends from: EntitySupport

Extends to: None

Corresponding ***:
* Database Table: INPUT_FILE_META_DATA
* Flat file class: None
* Repository interface: InputFileMetaDataRepository

[Back to top](#index)

##Component 2.11 InstanceEntitySupport
Data Stored/Description:
 * Stores date of corresponding sales day

Interacts with: None

Extends from: EntitySupport

Extends to: DriverInstance,IceCreamInstance,Inventory,RouteInstance,TruckInstance

Corresponding _____:
* Database Table: None
* Flat file class: None
* Repository interface: None

[Back to top](#index)

##Component 2.12 Inventory
Data Stored/Description:
 * Contains the Inventory of an associated TruckInstance (same sales day)
 * ??? Sales price ???
 * Contains associated IceCreamInstance object 

Interacts with: TruckInstance,IceCreamInstance

Extends from: InstanceEntitySupport

Extends to: InventoryLoss, BeginDayInventory,EndDayInventory

Corresponding _____:
* Database Table: None
* Flat file class: None
* Repository interface: None

[Back to top](#index)

##Component 2.13 InventoryLoss
Data Stored/Description:
 * Adds a storage for a Id number in lost inventory

Interacts with: None

Extends from: Inventory

Corresponding _____:
* Database Table: INVENTORY_LOSS
* Flat file class: None
* Repository interface: InventoryLossRepository

[Back to top](#index)

##Component 2.14 Route
Data Stored/Description:
 * Stores the ID for the route
 * A list of route instances 

Interacts with: Truck,RouteInstance

Extends from: ActivatableEntitySupport

Extends to: None

Corresponding _____:
* Database Table: ROUTE
* Flat file class: RouteFlatFileContainer
* Repository interface: RouteRepsoitory

[Back to top](#index)

##Component 2.15 RouteInstance
Data Stored/Description:
 * Stores an ID numeral for each Instance of RouteInstance
 * Stores a Route object (corresponds to the RouteInstance list in the Route class)
 * Stores a list of Zones
 * Stores a corresponding TruckInstance for that sales day

Interacts with: Route, TruckInstance, Zone

Extends from: InstanceEntitySupport

Extends to: None

Corresponding _____:
* Database Table: ROUTE_INSTANCE
* Flat file class: None
* Repository interface: RouteInstanceRepository

[Back to top](#index)

##Component 2.16 Truck
Data Stored/Description:
 * Stores numeral truck number from Truck input file
 * Stores a list of TruckInstances

Interacts with: TruckInstance

Extends from: ActivatableEntitySupport

Extends to: None

Corresponding _____:
* Database Table: TRUCK
* Flat file class: TruckFlatFileContainer
* Repository interface: TruckRepository

[Back to top](#index)

##Component 2.17 Truck Instance
Data Stored/Description:
 * Stores numerical ID for specific instance of TruckInstance
 * Stores a Truck Object (corresponding to list of TruckInstance in the Truck class)
 * Stores a list of BeginDayInventory objects (corresponds to  the beginning of specific sales day)
 * Stores a list of EndDayInventory objects (corresponds to the end of specific sales day)
 * Stores a list of InventoryLoss objects (corresponds to specific sales day)
 * Stores a RouteInstance object (corresponds to specific sales day)
 * Stores a DriverInstance object (corresponds to specific sales day)

Interacts with: RouteInstance,TruckInstance,BeginDayTnventory,InventoryLoss,DriverInstance

Extends from: InstanceEntitySupport

Extends to: None

Corresponding _____:
* Database Table: TRUCK_INSTANCE
* Flat file class: None
* Repository interface: TruckInstanceRepository

[Back to top](#index)

##Component 2.18 Zone
Data Stored/Description: 
 * Stores the name of the zone (retrieved from Zone input file)
 * Stores a City Object (City that this one is a part of)
 * Stores a list of RouteInstance 

Interacts with: City, RouteInstance

Extends from: ActivatableEntitySupport

Extends to: None

Corresponding _____:
* Database Table: ZONE
* Flat file class: None
* Repository interface: ZoneRepository

[Back to top](#index)