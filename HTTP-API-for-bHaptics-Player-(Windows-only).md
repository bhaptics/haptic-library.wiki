### Enabld Web UI must be checked!
![image](https://user-images.githubusercontent.com/1837913/70399743-07ec3e80-1a6a-11ea-8173-5a880fefcfdc.png)


By enabling the option, you can use HTTP requests which can fetch data from the bHaptics' Player, such as all of the paired devices as well as information about each device, such as the connection status and battery status. You can also make function calls to each device, to pair, unpair, ping, and enable/disable each device.


Some example calls using this interface: to poll for the device information the interface sends a request to http://localhost:15881/v1/api/devices, while to ping a device it calls http://localhost:15881/v1/api/ping?id=273463469948831. We use the localhost for our tests, as we test on the same computer, but by changing to the IP of the connected PCs this call will allow you to get the info from each remote computer directly. For the actions calls, such as ping, pair, and unpair, the id of the device is passed so that the action is applied to that specific device.


An example web user interface we used to test at  [this link](http://release.bhaptics.com/window/web-ui%201.4.0.zip), however the web-ui currently only runs on Google Chrome and isn't supported by other browsers.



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


### 4. Ping the device
* Request
```
http://localhost:15881/v1/api/ping?id={}
```


### 5. Unpair all the devices
* Request
```
http://localhost:15881/v1/api/unpairAll
```
