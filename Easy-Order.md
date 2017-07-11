## Easy Order Wiki!

#### Backend API design

### Tab1
1. post dish (provide name, price, picture)
2. get all dish information
3. post order as a user (provider user ID, [{dish ID: quantity}])
4. get order amount of dish (provide dish ID)
5. get rate of dish (provide dish ID)
6. post rate of dish (provide dish ID, user ID)

### Tab2
7. update retailer's location
   
   Http request
   ```
   http PUT http://<server-ip>/backend/current_location/ latitude=<num> longitude=<num>
   ```
8. get retailer's location  
   
   Http request
   ```
   http GET http://<server-ip>/backend/current_location/
   ```
   Json response
   ```
   {
     "latitude":"10",
     "longitude":"102"
   }
   ```
9. post arrival notification (triggered by geofencing)
10. get arrival notification (long poll)
11. add a pickup location  
   
   Http request  
   ```
   http POST http://<server-ip>/backend/pickup_locations/ latitude=<num> longitude=<num>
   ```
12. get all pickup location  
   
   Http request  
   ```
   http GET http://<server-ip>/backend/pickup_locations/
   ```
   Json response  
   ```
   [
     {
       "latitude":"10",
       "longitude":"102"
     },
     {
       "latitude":"30",
       "longitude":"-102"
     }
   ]
   ```
13. delete all pickup location  
   
   Http request  
   ```
   http DELETE http://<server-ip>/backend/pickup_locations/
   ```
### Tab3
13. post order paid (provide user ID)
14. get list of users (with whether user has paid) (long poll)
15. post "pick up" notification (provide user ID list)
16. get whether "pick up" notification triggered (provide user ID)(long poll)