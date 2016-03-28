### Index
* [Driver Upload File](#driver-upload-file-on-demand)
* [Load Route Price File](#load-route-price-file-on-demand)
* [Load Product Loss File](#load-product-loss-file-daily)
* [Load Driver Truck File](#load-driver-truck-file-daily)

[[Back to Wiki Home|home]]

I made these using the assumption that we are not going to be able to add to the given files and used them as a template for this formatting. As well the idea that it is easier to manage more "less complex files" than less "more complex files"

---

## DRIVER UPLOAD FILE (on demand) 

 Update current driver file with entries with corresponding action code. History versions of repository.

    HD SEQ#      YYYY-MM-DD 
    |Action Code||Driver Number||----Driver Name-----||Hourly wage|
    T #ROWS

HD header record, seq number must be next up value or reject file

action code = A = add , D = delete ( error if delete non existent or add already existing) 
driver number = 4 digit number with 0 fill, must be unique 
driver name = 20 characters, First initial and full last name with white space between, last names longer than 18 characters are cut at 18th character. 
Hourly wage = 4 digit number - first two will be dollars, second two will be cents, zero filled
TR trailer record, report error if number of data records is incorrect  

    HD 0053     2016-03-18
    A0023T Amarson0815
    A0345C Johnson1507
    D0018D Smith1367
    T  0003  
[Back to top](#index)
##LOAD ROUTE PRICE FILE (on demand) 

    HD SEQ#      YYYY-MM-DD 
    |Route Number||Item Number||New Price|
    T #ROWS

HD header record, seq number must be next up value or reject file 
route number = 4 digit number (zero fill) 
item number = 4 digit number (zero fill) 
New Price = 4 digits (no decimal, 2 digits before and after decimal point) 
TR trailer record, report error if number of data records is incorrect   

    HD 0001     2016-03-24
    002301180299
    000300200399
    T  0002
[Back to top](#index)
##LOAD PRODUCT LOSS FILE (daily)

    HD SEQ#      YYYY-MM-DD 
    TR|Truck Number|
    |Item Number||Loss Quantity|
    SR #ROWS FOR TRUCK
    T #ROWS IN FILE

HD header record, seq number must be next up value or reject file 
TR truck header record (error if truck not assigned to a route) 
Truck number = 4 digit number (zero fill) 
item number  = 4 digit number (zero fill) - error if not in truck inventory for corresponding day 
Loss quantity = 4 digit number(zero fill)- error if negative number, if number is greater than default inventory 
SR number of sale rows for that truck, report error if number of data records is incorrect 
TR trailer record, report error if number of data records is incorrect 

    HD 0001     2016-03-24
    TR 0031
    00200012
    01180007
    SR 0002
    T  0002
[Back to top](#index)
##LOAD DRIVER TRUCK FILE (daily) 

    HD SEQ#      YYYY-MM-DD 
    |Truck Number||Driver Number|
    T #ROWS

HD header record, seq number must be next up value or reject file
truck number = 4 digit number (zero fill) - error if truck doesn't exist
driver number = 4 digit number (zero fill) - error if driver doesn't exist
TR trailer record, report error if number of data records is incorrect  

    HD 0001     2016-03-24
    00020023
    00030020
    T  0002
[Back to top](#index)