### Index
* [Driver Upload File](#driver-upload-file-on-demand)
* [Load Route Price File](#load-route-price-file-on-demand)
* [Load Costs File](#costs-file-daily)
* [Load Driver Truck File](#load-driver-truck-file-daily)

[[Back to Wiki Home|home]]

I made these using the assumption that we are not going to be able to add to the given files and used them as a template for this formatting. As well the idea that it is easier to manage more "less complex files" than less "more complex files"
* {space} = one whitespace character

---

## DRIVER UPLOAD FILE (on demand) 

File name is driverUpload.txt

Set SEQ# to 0000 prior to final turn in 

 Update current driver file with entries with corresponding action code. History versions of repository.

    HD SEQ#      YYYY-MM-DD 
    |Driver Number|{space}|Hourly wage|
    T #ROWS

HD header record, seq number must be next up value or reject file

* driver number = 4 digit number with 0 fill, must be unique 
* Hourly wage = 4 digit number - first two will be dollars, second two will be cents, zero filled
* TR trailer record, report error if number of data records is incorrect  

Code

    HD 0053     2016-03-18
    0023 0815
    0345 1507
    T  0002  


[Back to top](#index)
##LOAD ROUTE PRICE FILE (on demand) 


Set SEQ# to 0000 prior to final turn in 

File name is routePrice.txt

    HD SEQ#      YYYY-MM-DD 
    R{space}|Route Number|
    |Item Number|{space}|Price Adjustment|
    C #Items
    T #ROWS

* HD header record, seq number must be next up value or reject file 
* R = route row (1 char)
* route number = 4 digit number (zero fill) 
* item number = 4 digit number (zero fill)  
* Price Adjustment = 4 digits (no decimal, 2 digits before and after decimal point) or a - with 3 digit number (zero fill)
* C = number of items (1 char)
* #Items (4 chars)
* TR trailer record, report error if number of data records is incorrect   

Code

      HD 0001     2016-03-24
      R 0023
      0118 0299
      0020 -399
      C 2
      R 0003
      0020 0395
      C 1
      T  0002

[Back to top](#index)
##COSTS FILE (daily)

Set SEQ# to 0000 prior to final turn in 

File name is cost.txt

    HD SEQ#      YYYY-MM-DD 
    TR|Truck Number|{space}|Total Gas Cost|{space}|Hours worked|
    |item #|{space}|quanity lost|
    SR #ROWS FOR TRUCK
    T #ROWS IN FILE

* HD header record, seq number must be next up value or reject file 
* TR truck header record (error if truck not assigned to a route) 
* Truck number = 4 digit number (zero fill) 
* Total Gas cost = 4 digits (no decimal, 2 digits before and after decimal point) 
* Hours worked = 4 digit number (zero fill) - 0 <= x <= 2400 representing the first two digits as the whole hour and the next two are the fraction of the hour
* item number  = 4 digit number (zero fill) - error if not in truck inventory for corresponding day 
* quantity lost = 4 digit number(zero fill)- error if negative number, if number is greater than default inventory 
* SR number of sale rows for that truck, report error if number of data records is incorrect 
* TR trailer record, report error if number of data records is incorrect 
* All trucks sent out for the day must exist in this file

Code

      HD 0001     2016-03-24
      TR 0031 7200 0858
      0020 0012
      0118 0007
      SR 0002
      T  0002

[Back to top](#index)
##LOAD DRIVER TRUCK FILE (daily) 

Set SEQ# to 0000 prior to final turn in 

File name is driverTruck.txt

    HD SEQ#      YYYY-MM-DD 
    |Truck Number|{space}|Driver Number|
    T #ROWS

* HD header record, seq number must be next up value or reject file
* truck number = 4 digit number (zero fill) - error if truck doesn't exist
* driver number = 4 digit number (zero fill) - error if driver doesn't exist
* TR trailer record, report error if number of data records is incorrect  

Code

      HD 0001     2016-03-24
      0002 0023
      0003 0020
      T  0002

[Back to top](#index)