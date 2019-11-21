### 1. How to set up 
#### 1.1. Download bHaptics Haptic Plugin from Unity Asset Store.

(https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647)
#### 1.2. Import all the bHaptics Plugins files to your project.

#### 1.3 Setup AndroidManifest.xml (This is for the bluetooth permission)
* Just copy `Assets/bHapticsManager/Plugins/Android/AndroidManifest-bhaptics.xml` to `Assets/Plugins/Android/AndroidManifest.xml` .

* Or, just add below into your AndroidManifest.xml
```
<manifest>
    <!--Bluetooth related permissions to connect bHaptics devices. -->
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    
     <!--File related permissions share paring device information with other apps. This is not necessary -->
     <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
     <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
</manifest>
```


#### 1.4 Build Setting 
* Change build setting to Android to enable the bHaptics Widget 

![image](https://user-images.githubusercontent.com/1837913/69311693-4adba300-0c70-11ea-8b66-7280718e415a.png)

* The bHaptics Widget manages pairing of bHaptics Devices in Android devices including Oculus Quest

![image](https://user-images.githubusercontent.com/1837913/69312647-e40bb900-0c72-11ea-9384-346a100a692b.png)


### 2. How to develop
#### 2.1. [bHapticsManager] 
* Add [bHapticsManager] prefab in to your scene. 

> [bHapticsManager] is located at 'Assets/bHapticsManager/Prefabs' foler. 
> ![image](https://user-images.githubusercontent.com/1837913/69308000-c4729180-0c6e-11ea-8d44-86d6c7813601.png)

#### 2.2. Add haptic feedback patterns into your game.
* Please refer to Section 4(How to use) : https://github.com/bhaptics/haptic-library/tree/master/samples/unity-plugin


#### 2.3. How to connect bHaptics devices in the Oculus Quest (bHaptics Widget)
* The overview of the bHaptics widget is as below.

![image](https://user-images.githubusercontent.com/1837913/69314151-bf194500-0c76-11ea-9971-201043b5827d.png)

* Add UI/EventSystem into your scene to trigger event to the bHaptics widget.

![image](https://user-images.githubusercontent.com/1837913/69315476-f4736200-0c79-11ea-8cd0-372dee26f248.png)

* Adjust the position of the [bHaptics Manager] to locate the desired position of `the bHaptics widget` game object.








