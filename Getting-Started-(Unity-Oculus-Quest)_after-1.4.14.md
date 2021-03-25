### 1. How to set up 
* Prerequisite: Oculus Integration Plugin(https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) 
#### 1.1. Download bHaptics Haptic Plugin from Unity Asset Store.

(https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647)
#### 1.2. Import all the bHaptics Plugin's files to your project.

#### 1.3 Setup AndroidManifest.xml (This is for the bluetooth permission)
* If you don't have one, make a new file to the path `Assets/Plugins/Android/AndroidManifest.xml`.
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.unity3d.player"
    android:versionCode="1"
    android:versionName="1.0" >

    <uses-sdk
        android:minSdkVersion="19"
        android:targetSdkVersion="23" />

    <application
      android:allowBackup="true"
      android:label="@string/app_name"
      android:supportsRtl="true" >
      <activity android:name="com.unity3d.player.UnityPlayerActivity" android:label="@string/app_name" android:screenOrientation="sensorPortrait" android:launchMode="singleTask" android:configChanges="mcc|mnc|locale|touchscreen|keyboard|keyboardHidden|navigation|orientation|screenLayout|uiMode|screenSize|smallestScreenSize|fontScale|layoutDirection|density" android:hardwareAccelerated="false">
        <intent-filter>
          <action android:name="android.intent.action.MAIN" />
          <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
        <meta-data android:name="unityplayer.UnityActivity" android:value="true" />
      </activity>
      <meta-data android:name="unityplayer.SkipPermissionsDialog" android:value="true" />
    </application>
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-feature android:name="android.hardware.vr.headtracking" android:version="1" android:required="true" />
</manifest>

```

* Or, just add the following into your AndroidManifest.xml
```
<manifest>
    <!--Bluetooth related permissions to connect bHaptics devices. -->
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
</manifest>
```

* Our devices are Bluetooth LE devices and requires those 4 permissions from android documentation
  * https://developer.android.com/guide/topics/connectivity/bluetooth-le
  * https://developer.android.com/reference/android/bluetooth/le/BluetoothLeScanner --> `startScan` requires two Location permissions.
  

#### 1.4 Build Setting 
* Change the build setting to Android to enable the bHaptics Widget.

![image](https://user-images.githubusercontent.com/1837913/69311693-4adba300-0c70-11ea-8b66-7280718e415a.png)

* The bHaptics Widget manages the pairing of bHaptics Devices with Android devices, including Oculus Quest.

![android widget](https://user-images.githubusercontent.com/15921608/77619043-bd3ff500-6f7a-11ea-8f11-8f4313d1887f.png)


### 2. How to setup in your scene
#### 2.1. [bHapticsManager] 
* Add the [bHapticsManager] prefab to your scene. 

> [bHapticsManager] is located at 'Assets/bHapticsManager/Prefabs' folder. 
> ![bHapticsManagerPrefab](https://user-images.githubusercontent.com/15921608/77615850-acd84c00-6f73-11ea-9371-2d590752f5d3.png)

#### 2.2. Adding haptic feedback patterns to your game.
* Please refer to Section 4(How to use) : https://github.com/bhaptics/haptic-library/tree/master/samples/unity-plugin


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
