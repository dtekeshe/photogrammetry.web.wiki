# Point Location Create Read Update Delete (CRUD)
- The Point Location Window to have:

1. CREATE
* House Number text box
* Street Name lookup box
* 'Save' Button which will CREATE a record in a database

2. READ
* Point Location Dots will be read from database when map is initialized
* If another user CREATE a Point Location, all active users will READ the dot
* On mouse hover or click, the Point Location Window is displayed
* A SEARCH button will be created below the CREATE MEASUREMENT button
* On click, a Point Location Search Window will be opened
* Search by: House Number and/or street name
* When multiple results, display a selection list
* On selection, display Point Location Window and Center Map

3. UPDATE
* Any changes made to Point Location Window are refreshed into database
* Any active user will have their Point Location Window refreshed as well

4. DELETE
* Point Location Window will have a 'Delete' button
* On click, a confirmation window with password prompt is displayed
* On delete confirmation, point location is deleted from window and database
* Any active user will have their Point Location Window deleted as well