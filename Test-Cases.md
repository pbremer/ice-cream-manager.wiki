Test Number	Test Stategy	File	Type	Description	Input	Input File Name	Expected Outcome	Actual Outcome	Pass/ Fail	Notes - if fail	Remedy - if fail
1	Error in header/trailer	ALL	Error	Date is less than current date (Header)	File with incorrect date in header	cityUpload_TC01, dailyInventory_TC01, dailySales_TC01, loadTruck_TC01, routeUpload_TC01, truckRouteUpload_TC01, truckUpload_TC01	Error ask to upload new file, write error to output file				
2			Error	Out of sequence (Header)	File with incorrect seq num in header	Must be on seq 2 or higher  cityUpload_TC02, dailyInventory_TC02, dailySales_TC02, loadTruck_TC02, routeUpload_TC02, truckRouteUpload_TC02, truckUpload_TC02					
3			Error	Incorrect number of rows in trailer - too many	File with number of rows to big in trailer	cityUpload_TC03, dailyInventory_TC03, dailySales_TC03, loadTruck_TC03, routeUpload_TC03, truckRouteUpload_TC03, truckUpload_TC03					
4			Error	Incorrect number of rows in trailer - too few	File with number of rows to small in trailer	cityUpload_TC04, dailyInventory_TC04, dailySales_TC04, loadTruck_TC04, routeUpload_TC04, truckRouteUpload_TC04, truckUpload_TC04					
5	Error in body of file		Error	Digit error (extra zeros, illegal characters)	File with illegal characters		Keep parsing file, flag that line, add error to output file				
6		City upload file (cityUpload.txt)	Error	Repeat city label	File with two of the same city labels	cityUpload_TC06					
7			Error	City larger than 20 characters	File with a city that has more than 20 characters in the name	cityUpload_TC07					
8			Error	City label larger than 20 characters	File with a city label that has more than 20 characters in the name	cityUpload_TC08					
9		Route upload file (routeUpload.txt)	Error	Action code not A, C, or D	File with an action code of B, E, etc	routeUpload_TC09					
10			Error	More than 10 routes	File with more than 10 routes	routeUpload_TC10					
11			Error	Add route that already exists	File with a route that already exists with action code of A	routeUpload_TC11					
12			Error	Deleting a route that doesnt exist	File with a route that doesn't exist with action code of D	routeUpload_TC12					
13			Error	Changing a route that doesnt exist	File with a route that doesn't exist with action code of C	routeUpload_TC13					
14			Error	Using city labels that dont exist	File with a city label that doesn't exist	routeUpload_TC14					
15		Truck Route File (truckRouteUpload.txt)	Error	Assign a truck number that doesn't exist	File with a truck number that doesn't exist	truckRouteUpload_TC15					
16			Error	Assign a route number that doesn't exist	File with a route number that doesn't exist	truckRouteUpload_TC16					
17		Load Ice cream truck file (loadTruck.txt)	Error	Truck number doesn't exist	File with a truck number that doesn't exist	loadTruck_TC17 (truck 100 should not exist)					
18			Error	Ice cream number doesn't exist	File with an ice cream that doesn't exist	loadTruck_TC18 (ice cream 200 should not exist)					
19			Error	Number of rows for truck doesn't match actual number of rows	File with incorrect truck number of rows	loadTruck_TC19					
20			Error	Item number not in repository	File with an item number that doesnt exist						
21			Error	New inventory amount is negative	File with a new inventory amount is negative	loadTruck_TC21 (ice cream 0001 must only start with 9 or less)					
22		Load Ice cream truck sales (dailySales.txt)	Error	Truck number wasn't sent out at beginning of the day	File with a truck not sent out	dailySales_TC22 (Truck 0002 wasn't sent out)					
23			Error	Item number wasn't on the truck	File with an item number that wasn't on truck	dailySales_TC23 (Item 3456 wasn't on truck)					
24			Error	Item number not in inventory	File with an item number that isn't in inventory	dailySales_TC24 (Item 3457 wasn't isnt in inventory)					
25			Error	Number of rows for truck doesn't match actual number of rows	File with incorrect truck number of rows	dailySales_TC25					
26			Error	Final quantity higher than start of day inventory or truck	File with final quantity sales greater than start of day inventory	dailySales_TC26 (TR0001 Item0118 must be 19 or less at start of day)					
27			Error	Final Quantity less than start of day inventory for truck (neg number)	File with negative quantity	dailySales_TC27					
28			Error	Number of items less than number of items from beginning of day	File with less items accounted for	dailySales_TC28 (item 0118 must be on tr 0001 at beginning of day)					
29			Error	Number of items greater than number of items from beginning of day	File with more items accounted for	dailySales_TC29 (item 120 was not sent out on truck 0001)					
30		Load inventory update (dailyInventory.txt)	Error	Quantity of ice cream is less than zero	File with quantity negative	dailyInventory_TC30					
31			Error	Price of ice cream is less than 1	File with price zero	dailyInventory_TC31					
32			Error	New item not in inventory does not have price	File with new item without a price	dailyInventory_TC32 (Item 2 not in inventory)					
33			Error	New item not in inventory does not have description	File with new item without a description	dailyInventory_TC33 (Item 3 not in inventory)					
Extra Functionality Files											
34	Error in Body of File	DRIVER UPLOAD FILE (driverUpload.txt)	Error	Driver number already exists	File with driver number already exists	driverUpload_TC34 (Driver 816 should exist)	Keep parsing file, flag that line, add error to output file				
35		LOAD ROUTE PRICE FILE (routePrice.txt)	Error	Route number not in repository	File with route number not in repository	routePrice_TC35 (Route 25 should not exist)					
36			Error	Item number not in repository	File with item number not in repository	routePrice_TC35 (item 8000 should not exist)					
37			Error	Price adjusted into negative	File with negative price adjustment						
38			Error	C number wrong	File with wrong number of lines for route						
39		Costs File (cost.txt)	Error	Truck not assigned to route	File with a truck not assigned a route						
40			Error	Hours worked less than 0	File with hours worked less than 0						
41			Error	Hours worked greater than 2400	File with hours worked more than 2400						
42			Error	Item number not on truck	File with item not on truck 						
43			Error	negative quatity lost	File with negative quantity lost						
44			Error	more than starting day inventory	File with more than starting day inventory						
45			Error	number of data records is incorrect	File with SR number wrong						
46			Error	Truck sent out not in this file	File without a truck that was sent out						
47		LOAD DRIVER TRUCK FILE (driverTruck.txt)	Error	truck doesn't exist	File with truck num that doesn't exist						
48			Error	driver doesn't exist	File with driver num that doesnt exist						
Other											
49	Sequence		Sequence of files out of order								
50			sequence of files in order								
51	GUI		Info on GUI	user chooses Entity and entity # with dates - top	Truck - 0001 - 4/18 - 4/21		2 graphs with all of the correct info				
52				user chooses Entity and entity # with dates - Bottom	Truck - 0001 - 4/18 - 4/21		4 rows with appropriate truck, driver, route, and label info				
53											
54											