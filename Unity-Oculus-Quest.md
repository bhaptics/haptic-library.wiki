# Unity-Oculus Quest

### Before starting
* Prerequisite: [Oculus Integration Plugin](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) 
* Check out [Getting Started Guide](https://github.com/bhaptics/haptic-library/wiki/Unity-Getting-Started)
* **Caution!!** This guide is assuming that all the setting in `Getting Started` is setup as below.

![image](https://user-images.githubusercontent.com/1837913/87379765-f3f25780-c5cb-11ea-9e50-b32309acf7b1.png)


 
### Switch to android
* Change the build setting to Android to enable the bHaptics Widget.

![image](https://user-images.githubusercontent.com/1837913/69311693-4adba300-0c70-11ea-8b66-7280718e415a.png)



### Set up AndroidManifest.xml
* This is for connecting bhaptics devices to the Quest.(Bluetooth permissions)
* Just add the following lines into your AndroidManifest.xml
```
<manifest>
    <!--Bluetooth related permissions to connect bHaptics devices. -->
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
</manifest>
```
* `or` Copy `Assets/Bhaptics/SDK/Plugins/Android/AndroidManifest-bhaptics.xml` to your `Assets/Plugins/Android/AndroidManifest.xml`


### Add bHaptics Widget


### 3. Interacting with the bHaptics widget with the Oculus Quest
* You can manage pairing and connection with bHaptics devices via bHaptics Widget
* The overview of the bHaptics widget is as follows.

![widget_Explain](https://user-images.githubusercontent.com/15921608/77619660-0a709680-6f7c-11ea-888b-e7f36156ccfa.png)

#### 3.1. [bHapticsAndroidWidget]
* Add the [bHapticsAndroidWidget] prefab to your scene.

> [bHapticsAndroidWidget] is located at 'Assets/bHapticsManager/Prefabs/Android/Widget' folder.
![AndroidWidget](https://user-images.githubusercontent.com/15921608/77620760-6c320000-6f7e-11ea-9ad5-ec80aefc35ff.png)


#### 3.2. If you don't have one, add the UI/EventSystem to your scene in order to trigger events with the bHaptics widget.

![eventSystem](https://user-images.githubusercontent.com/15921608/77620853-a26f7f80-6f7e-11ea-82f1-dc5b4ce5583e.png)

#### 3.3. Triggering buttons in the scene
* You can download the example package file(https://github.com/bhaptics/quest-unity-example/releases/tag/0.1), or check out github (https://github.com/bhaptics/quest-unity-example)

##### 3.3.1 Pointing based interaction (via raycasting) 
* located at `Assets/bHaptics/QuestIntegration/Scenes/1. Collision Example.unity`
[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/3gNBfKqrS3Q/0.jpg)](http://www.youtube.com/watch?v=3gNBfKqrS3Q)
* http://www.youtube.com/watch?v=3gNBfKqrS3Q


##### 3.3.2 Collision based interaction (via collision or trigger) 
* located at `Assets/bHaptics/QuestIntegration/Scenes/2. pointing Example.unity`
[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/nbi0LhzIo9Q/0.jpg)](http://www.youtube.com/watch?v=nbi0LhzIo9Q)

* http://www.youtube.com/watch?v=nbi0LhzIo9Q


##### 3.3.3 Custom UI : you can make your own UI
* located at `Assets/ThrillOfTheFight_DemoUI/ui demo.unity`

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/PrqN0G3_MJs/0.jpg)](http://www.youtube.com/watch?v=PrqN0G3_MJs)

* http://www.youtube.com/watch?v=nbi0LhzIo9Q


### 4. Optimization
* Turn off `visualize feedback` on BhapticsManager

visualization is only for dev purpose, so turn off for your production build. 
