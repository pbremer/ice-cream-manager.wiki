### Index
* [Driver Upload File](#driver-upload-file-on-demand)
* [Load Route Price File](#load-route-price-file-on-demand)
* [Load Costs File](#costs-file-daily)
* [Load Driver Truck File](#load-driver-truck-file-daily)

[[Back to Wiki Home|home]]

I made these using the assumption that we are not going to be able to add to the given files and used them as a template for this formatting. As well the idea that it is easier to manage more "less complex files" than less "more complex files"

---

## DRIVER UPLOAD FILE (on demand) 

 Update current driver file with entries with corresponding action code. History versions of repository.

    HD SEQ#      YYYY-MM-DD 
    |Action Code||Driver Number||Hourly wage|
    T #ROWS

HD header record, seq number must be next up value or reject file

* action code = A = add , D = delete ( error if delete non existent or add already existing) 
* driver number = 4 digit number with 0 fill, must be unique 
* Hourly wage = 4 digit number - first two will be dollars, second two will be cents, zero filled
* TR trailer record, report error if number of data records is incorrect  

Code

    HD 0053     2016-03-18
    A002308150815
    A034515070815
    D0018
    T  0003  


[Back to top](#index)
##LOAD ROUTE PRICE FILE (on demand) 

    HD SEQ#      YYYY-MM-DD 
    |Route Number||Item Number||New Price|
    T #ROWS

* HD header record, seq number must be next up value or reject file 
* route number = 4 digit number (zero fill) 
* item number = 4 digit number (zero fill) 
* New Price = 4 digits (no decimal, 2 digits before and after decimal point) 
* TR trailer record, report error if number of data records is incorrect   

Code

      HD 0001     2016-03-24
      002301180299
      000300200399
      T  0002

[Back to top](#index)
##COSTS FILE (daily)

    HD SEQ#      YYYY-MM-DD 
    TR|Truck Number||Total Gas Cost||Hours worked|
    |item #||quanity lost|
    SR #ROWS FOR TRUCK
    T #ROWS IN FILE

* HD header record, seq number must be next up value or reject file 
* TR truck header record (error if truck not assigned to a route) 
* Truck number = 4 digit number (zero fill) 
* Total Gas cost = 4 digits (no decimal, 2 digits before and after decimal point) 
* Hours worked = 4 digit number (zero fill) - 0 <= x <= 24
* item number  = 4 digit number (zero fill) - error if not in truck inventory for corresponding day 
* quantity lost = 4 digit number(zero fill)- error if negative number, if number is greater than default inventory 
* SR number of sale rows for that truck, report error if number of data records is incorrect 
* TR trailer record, report error if number of data records is incorrect 

Code

      HD 0001     2016-03-24
      TR 003172000008
      00200012
      01180007
      SR 0002
      T  0002

[Back to top](#index)
##LOAD DRIVER TRUCK FILE (daily) 

    HD SEQ#      YYYY-MM-DD 
    |Truck Number||Driver Number|
    T #ROWS

* HD header record, seq number must be next up value or reject file
* truck number = 4 digit number (zero fill) - error if truck doesn't exist
* driver number = 4 digit number (zero fill) - error if driver doesn't exist
* TR trailer record, report error if number of data records is incorrect  

Code

      HD 0001     2016-03-24
      00020023
      00030020
      T  0002

[Back to top](#index)