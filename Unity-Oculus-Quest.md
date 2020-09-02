
* Video Tutorial: https://www.youtube.com/watch?v=H9-ascLEI70

### Before starting
* Prerequisite: [Oculus Integration Plugin](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022) 
* Set up the scene with the guide. [Getting Started Guide](https://github.com/bhaptics/haptic-library/wiki/Unity-Getting-Started)
* **Caution!!** This document is assuming that all the setting in `Getting Started` is setup as below.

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


### Add `bHaptics Widget`
* Pairing and connecting with bHaptics devices managed by `bHaptics Widget`.
* The overview of the bHaptics widget is as follows.

![image](https://user-images.githubusercontent.com/1837913/87386429-6c144980-c5db-11ea-976c-d50573c86ce2.png)




* We have four types of the Bhaptics widget located at `Assets/Bhaptics/SDK/Prefabs/Android` 
and you can select anything according to your taste.

```
[bHapticsAndroidWidget-Dark]
[bHapticsAndroidWidget-Light]
[bHapticsAndroidWidget_Simple-Dark]
[bHapticsAndroidWidget_Simple-Light]
```
![image](https://user-images.githubusercontent.com/1837913/87383764-1b99ed80-c5d5-11ea-899c-19bbee1d7b5c.png)

![img](https://user-images.githubusercontent.com/1837913/87386526-a1b93280-c5db-11ea-914d-9dccd090c735.gif)


* **Caution** If you don't have event system in your scene, add the UI/EventSystem to your scene in order to trigger events with the bHaptics widget.

![img](https://user-images.githubusercontent.com/1837913/87386363-46874000-c5db-11ea-9c8a-fea9f7d94f10.gif)


### Triggering buttons in the scene
* You can download the example package file(https://github.com/bhaptics/quest-unity-example/releases), or check out github (https://github.com/bhaptics/quest-unity-example)

##### 1. Collision based interaction (via collision or trigger) 
* located at `Assets/BhapticsIntegration/QuestIntegration/Scenes/1. Collision Example.unity`

![img](https://user-images.githubusercontent.com/1837913/87384469-c9f26280-c5d6-11ea-874e-08d56ee42d31.gif)


##### 2. Pointing based interaction (via raycasting) 
* located at `Assets/BhapticsIntegration/QuestIntegration/Scenes/2. pointing Example.unity`

![img](https://user-images.githubusercontent.com/1837913/87384240-34ef6980-c5d6-11ea-81c6-7993406f7c39.gif)

#### 3. You can make your own UI
* located at `Assets/ThrillOfTheFight_DemoUI/ui demo.unity`

![img](https://user-images.githubusercontent.com/1837913/87384925-e5aa3880-c5d7-11ea-9e7a-825d89b4977d.gif)


