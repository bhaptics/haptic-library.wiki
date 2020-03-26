## This document is for 1.4.14 previous versions 

### 1. How to set up 
* Prerequisite: Oculus Integration Plugin(https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) 
#### 1.1. Download bHaptics Haptic Plugin from Unity Asset Store.

(https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647)
#### 1.2. Import all the bHaptics Plugin's files to your project.

#### 1.3 Setup AndroidManifest.xml (This is for the bluetooth permission)
* If you don't have one, make a new file to the path `Assets/Plugins/Android/AndroidManifest.xml` .
* If you don't want to require files permission, you can delete ' READ_EXTERNAL_STORAGE, WRITE_EXTERNAL_STORAGE' permission. However, bluetooth permission is always required to work with bHaptics devices.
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

    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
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
    
     <!--File related permissions share paring device information with other apps. This is not necessary -->
     <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
     <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
</manifest>
```


#### 1.4 Build Setting 
* Change the build setting to Android to enable the bHaptics Widget.

![image](https://user-images.githubusercontent.com/1837913/69311693-4adba300-0c70-11ea-8b66-7280718e415a.png)

* The bHaptics Widget manages the pairing of bHaptics Devices with Android devices, including Oculus Quest.

![image](https://user-images.githubusercontent.com/1837913/69312647-e40bb900-0c72-11ea-9384-346a100a692b.png)


### 2. How to setup in your scene
#### 2.1. [bHapticsManager] 
* Add the [bHapticsManager] prefab to your scene. 

> [bHapticsManager] is located at 'Assets/bHapticsManager/Prefabs' folder. 
> ![image](https://user-images.githubusercontent.com/1837913/69308000-c4729180-0c6e-11ea-8d44-86d6c7813601.png)

#### 2.2. Adding haptic feedback patterns to your game.
* Please refer to Section 4(How to use) : https://github.com/bhaptics/haptic-library/tree/master/samples/unity-plugin


### 3. Interacting with the bHaptics widget with the Oculus Quest
* You can manage pairing and connection with bHaptics devices via bHaptics Widget
* The overview of the bHaptics widget is as follows.

![image](https://user-images.githubusercontent.com/1837913/69314151-bf194500-0c76-11ea-9971-201043b5827d.png)

#### 3.1. To place the in-game location of the widget, adjust the position and scale of the [bHapticsManager] and the widget will be spawned underneath it. Ensure that it is in a position where the user can easily see and interact with it.

![image](https://user-images.githubusercontent.com/1837913/69388779-5cbf5380-0d0d-11ea-8e23-7aee667ba540.png)


#### 3.2. If you don't have one, add the UI/EventSystem to your scene in order to trigger events with the bHaptics widget.

![image](https://user-images.githubusercontent.com/1837913/69315476-f4736200-0c79-11ea-8cd0-372dee26f248.png)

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
