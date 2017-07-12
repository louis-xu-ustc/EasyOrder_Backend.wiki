## Easy Order Wiki!

#### Backend API design

### Base URL  
http://54.202.127.83/backend

### Tab1
1. post dish (provide name, price, picture)

```
http POST <BaseURL>/dish/ name=<string> price=<int> rate=<float> rateNum=<int> photo=<base64 encoded picture>
```

2. get all dish information

```
http GET <BaseURL>/dish/
```
```
[
  {
    "name":"pizza",
    "price":20,
    "rate":3.5,
    "rateNum":3,
    "photo":"/media/dishes/33a797d3-913.jpg",
    "id":1
  },
  {
  ...
  }
]
```

~~get rate of dish (provide dish ID)~~ (Duplicated Function)

3. get/delete certain dish

```
http GET <BaseURL>/dish/<id>
```
```
http DELETE <BaseURL>/dish/<id>
```

4. post order as a user (provider user ID, [{dish ID: quantity}])
5. get order amount of dish (provide dish ID)  
6. post rate of dish (provide dish ID, user ID)

### Tab2
7. update retailer's location  

```
http PUT  <BaseURL>/current_location/ latitude=<num> longitude=<num>
```
8. get retailer's location  
  
```
http GET <BaseURL>/current_location/
```
```
{
  "latitude":"10",
  "longitude":"102"
}
```
9. post arrival notification (triggered by geofencing)

```
http PUT <BaseURL>/notification/ content=<string>
```
10. get arrival notification (long poll)

```
http GET <BaseURL>/notification/
http GET <BaseURL>/notification/<last-timestamp>/
```
```
// there is a new notification
{
    "content": "hello",
    "modified_at": "1499745017",
    "notification": true
}
```
```
// no new notification
{
    "notification": false
}
```
11. add a pickup location   

```
http PUT <BaseURL>/pickup_locations/ latitude=<num> longitude=<num>
```
12. get all pickup location  

```
http GET <BaseURL>/pickup_locations/
```  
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

```
http DELETE <BaseURL>/pickup_locations/
```
### Tab3
13. post order paid (provide user ID)
14. get list of users (with whether user has paid) (long poll)
15. post "pick up" notification (provide user ID list)
16. get whether "pick up" notification triggered (provide user ID)(long poll)