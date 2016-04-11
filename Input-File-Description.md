### Index
* [Header](#header)
* [Trailer](#trailer)
* [City Upload File](#city-upload-file-on-demand)
* [Route Upload File](#route-upload-file-on-demand)
* [Truck Upload File](#truck-upload-file-on-demand)
* [Load Truck Route File](#load-truck-route-file-daily)
* [Load Ice Cream Truck](#load-ice-cream-truck-on-demand---only-if-a-truck-has-a-change-to-the-default-inventory)
* [Load Ice Cream Truck Sales](#load-ice-cream-truck-sales-daily)
* [Load Inventory Update](#load-inventory-update-daily)

[[Back to Wiki Home|home]]

---

Be sure to update your artifacts with any assumptions, business rules and the order that files must be loaded.

Generate log file(s) with output of run sequence - execution and errors.

Header and Trailer records on ALL files

## Header
    HD<space>SEQ#(4 digits - zero fill)<6 spaces>YYYY-MM-DD<remainder of line to file record size is spaces> 
[Back to top](#index)

## Trailer
    T<space>#ROWS(4 digits - zero fill)
[Back to top](#index)

Log errors as they occur, process entire file. Errors corrected with submission of next version of the file.


on demand file MUST run before the daily file sequence can occur


## CITY UPLOAD FILE (on demand)

Set SEQ# to 0102 prior to final turn in
File name is cityUpload.txt

Empty current City file and replace with entries in this file. Delete all entries in the Route repository. History versions of repository. 

    HD SEQ#      YYYY-MM-DD 
    |------city label----||------city name-----||state|
    T #ROWS

* HD header record, seq number must be next up value or reject file, date equal or greater than previous run otherwise reject file
* city label = 20 characters
* city = 20 characters
* state = 2 characters
* T trailer record, report error if number of data records is incorrect  

Code

    HD 0103     2016-03-01
    Dearborn 1          Dearborn            MI
    Dearborn 2          Dearborn            MI
    Dearborn 3          Dearborn            MI
    T 0003   

[Back to top](#index)
## ROUTE UPLOAD FILE (on demand) 

Set SEQ# to 0052 prior to final turn in
File name is routeUpload.txt

MUST run if CITY UPLOAD run, otherwise can run independently. Hostpory version of the repository. 

    HD SEQ#      YYYY-MM-DD 
    |action code||Route Number||-----city label-----|*10
    T #ROWS

only records to update on the file
* HD header record, seq number must be next up value or reject file, date equal or greater than previous run otherwise reject file
* action code, A = Add, C = Change, D = Delete (error if: action code not A C or D, A and route already exists, C and route doesn't exist, D and route doesn't exist)
* route number = 4 digit integer (zero fill)
* city label = 20 characters each, 10 city labels locations, 1 or more must have a value, spaces in field if no value
error if zero city labels for A or C action code or city label(s) on D action code
C action replaces current city labels with city lables from file
error if city label is NOT in City repository - names ARE case sensitive - route not added or changed
a city label can occur in only one route 
* T trailer record, report error if number of data records is incorect  

Code

    HD 0053     2016-03-18
    A0001Dearborn 1          Dearborn 2          Dearborn 3
    C0003Royal Oak
    D0005
    T 0003  
[Back to top](#index)
## TRUCK UPLOAD FILE (on demand) 

Set SEQ# to 0001 prior to final turn in
File name is truckUpload.txt

     HD SEQ#      YYYY-MM-DD 
    |Truck Number|
    T #ROWS

* HD header record, seq number must be next up value or reject file, date equal or greater than previous run otherwise reject file
* truck number = 4 digit number (zero fill)
* T trailer record, report error if number of data records is incorrect  

Code

    HD 0001     2016-03-24
    0001
    0010
    0110
    T 0003

[Back to top](#index)
## LOAD TRUCK ROUTE FILE (daily) 

Set SEQ# to 9999 prior to final turn in
File name is truckRouteUpload.txt

Does not have to be a truck assigned to every route.

    HD SEQ#      YYYY-MM-DD 
    |Truck Number||Route Number|
    T #ROWS

* HD header record, seq number must be next up value or reject file, date equal or greater than previous run otherwise reject file
* truck number = 4 digit number (zero fill), error if not in truck repository 
* route number = 4 digit number (zero fill), error if not in route repository
* T trailer record, report error if number of data records is incorrect  

Code

    HD 0001     2016-03-24
    00010001
    00100003
    01180005
    T 0003

[Back to top](#index)
## LOAD ICE CREAM TRUCK (on demand - only if a truck has a change to the default inventory)

Set SEQ# to 9999 prior to final turn in
File name is loadTruck.txt

NOTE: 
the default inventory list MUST be able to be updated in your application by the user
must allow for a max of 5 items (for testing) for default
truck inventory consists of item and quantity
a truck MAY have up to 10 items after adjustments (can add 10 - number of default items to a truck)
if company inventory is less than requested level assign amount in inventory or if company inventory is zero assign zero  
default item not on the truck has quantity of zero but still counts as an item (relating to having a max of 10 items)
error if item number not in item repository

    HD SEQ#      YYYY-MM-DD 
    TR|Truck Number|
    |Item Number||Adjustment Quantity|
    IR #ROWS FOR TRUCK
    T #ROWS IN FILE
  

* HD header record, seq number must be next up value or reject file, date equal or greater than previous run otherwise reject file
* TR truck header record (error if truck not assigned to a route)
* truck number = 4 digit number (zero fill)
* item number  = 4 digit number (zero fill) - add item to truck inventory if item is NOT in default inventory list
* adjustment quantity = 4 digit number(zero fill)
* IR number of adjustment rows for that truck, report error if number of data records is incorrect
* T trailer record, report error if number of data records is incorrect (count does NOT include TR and IR records)  

Code

    HD 0001     2016-03-12
    TR 0001
    0001-007 (7 less than default value of item 0001, error if new inventory amount is negative)
    00170003 (3 more than default value of item 0017 since it is in default inventory)
    01180005 (add item 118 with a quantity of 5 since item 0118 is not in default inventory)
    IR 0003
    TR 0002
    01180005
    IR 0001
    T 0004

[Back to top](#index)
## LOAD ICE CREAM TRUCK SALES (daily)

Set SEQ# to 9998 prior to final turn in
File name is dailySales.txt

    HD SEQ#      YYYY-MM-DD 
    TR|Truck Number|
    |Item Number||Final Quantity|
    SR #ROWS FOR TRUCK
    T #ROWS IN FILE
  

* HD header record, seq number must be next up value or reject file, date equal or greater than previous run otherwise reject file
* TR truck header record (error if truck not assigned to a route)
* truck number = 4 digit number (zero fill)
* item number  = 4 digit number (zero fill) - add item to truck inventory if item is NOT in default inventory list
* final quantity = 4 digit number(zero fill) - number left on the truck (not sold)
* SR number of sale rows for that truck, report error if number of data records is incorrect
* T trailer record, report error if number of data records is incorrect (count does NOT include TR and SR records)  

Code

    HD 0009     2016-03-12
    TR 0001
    00010001  
    00170002
    01180003
    SR 0003
    TR 0002
    01180003
    SR 0001
    T 0004

* sales equals start of day inventory minus end of day inventory
* error if final quantity higher than starting quantity 
* error if negative final quantity 
* error if inventory items do not match starting inventory items (load at start of day 5 items but sales file has 4 or 7 item sold)  

[Back to top](#index)
## LOAD INVENTORY UPDATE (daily)

Set SEQ# to 9997 prior to final turn in 
File name is dailyInventory.txt

* Replace current warehouse inventory with quantity from file (no quantity checks with other files)
* quantity must be zero or greater
* price must be greater than zero
* item number NOT in inventory repository is an ADD, must have price and description otherwise error 

Code

    HD SEQ#      YYYY-MM-DD 
    |Item Number||Warehouse Quantity||Price||Description|
    T #ROWS IN FILE
  

* HD header record, seq number must be next up value or reject file, date equal or greater than previous run otherwise reject file
* item number  = 4 digit number (zero fill) - add item to company inventory if item is NOT in inventory list
* warehouse quantity = 6 digit number(zero fill)
* Price = 4 digits (no decimal, 2 digits before and after decimal point)
* Description = 30 characters
* T trailer record, report error if number of data records is incorrect

if item exists
 update price if Price is not zero
 update description if Description is not spaces

[Back to top](#index)