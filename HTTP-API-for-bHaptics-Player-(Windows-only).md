### Enabld Web UI must be checked!
![image](https://user-images.githubusercontent.com/1837913/70399743-07ec3e80-1a6a-11ea-8173-5a880fefcfdc.png)


### 1. Getting device list 

* Request
```
http://localhost:15881/v1/api/devices
```

* Expected Response
```json
[{"paired":true,"id":"263687056127014","enabled":true,"connected":"Disconnected","name":"Tactot3_V1.1","battery":-1,"positionType":"Vest"}]
```

### 2. Pair the device
* Request
```
http://localhost:15881/v1/api/pair?id={}
```


### 3. Unpair the device
* Request
```
http://localhost:15881/v1/api/unpair?id={}
```

### 4. Unpair all the devices
* Request
```
http://localhost:15881/v1/api/unpairAll
```
