# 30 minutes Application Guide 


### 1. Download bHaptics player and connect the gears (5min) 
* https://www.bhaptics.com/support/quickstart/ 


### 2. Download and import the SDK (5min) 
* https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647

![gif](https://user-images.githubusercontent.com/1837913/83234913-06573400-a1cc-11ea-844d-33e43e9a505c.gif)

### 3. Try haptic patterns provided in the SDK. (10 min) 
* Haptic pattern assets are located in Assets/HapticPatterns and you can test it by just clicking `Play` button!

![img](https://user-images.githubusercontent.com/1837913/87137399-c9f11a80-c2d7-11ea-9dd3-28c79744b16f.gif)

* You can find over 200 different haptic feedback files/patterns [here](https://codeload.github.com/bhaptics/haptic-guide/zip/master). 

* `Or` you can make your own patterns using bHaptics designer.
  * [bHaptics designer](https://designer.bhaptics.com)
  * [Tutorial for the bHaptics designer](https://youtu.be/Pyq9GHdchzc)


### 4. Not let's start adding haptic patterns into your scene. (5min) 

Add the [bHaptics] Prefab to your scene. 

[bHaptics] is located in Assets/Bhaptics/SDK/Prefabs 

// PIC




## 5. Apply to your script by adding ``ONE LINE OF CODE`` (10min) 
 
```
GetComponent<TactSource>().Play(); 
```

![gif](https://user-images.githubusercontent.com/1837913/83235305-a3b26800-a1cc-11ea-9fcb-721d2f9c9b70.gif)


 