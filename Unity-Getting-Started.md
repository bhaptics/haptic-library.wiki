# 30 minutes Application Guide 

* Video Turial: https://www.youtube.com/watch?v=21xG4jDgJJE


### 1. Download bHaptics player and connect the gears (5min) 
* https://www.bhaptics.com/support/quickstart/ 


### 2. Download and import the SDK (5min) 
* https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647

![gif](https://user-images.githubusercontent.com/1837913/83234913-06573400-a1cc-11ea-844d-33e43e9a505c.gif)

### 3. Try haptic patterns provided in the SDK. (5 min) 
* Haptic pattern assets are located in Assets/Bhaptics/HapticPatterns and you can test it by just clicking `Play` button!

![img](https://user-images.githubusercontent.com/1837913/87137399-c9f11a80-c2d7-11ea-9dd3-28c79744b16f.gif)

* You can find over 200 different haptic feedback files/patterns [here](https://codeload.github.com/bhaptics/haptic-guide/zip/master). 

* `Or` you can make your own patterns using bHaptics designer.
  * [bHaptics designer](https://designer.bhaptics.com)
  * [Tutorial for the bHaptics designer](https://youtu.be/Pyq9GHdchzc)


### 4. Now let's set up your scene. (5min) 

* Add the [bHaptics] Prefab to your scene. 

[bHaptics] is located in `Assets/Bhaptics/SDK/Prefabs `

![img](https://user-images.githubusercontent.com/1837913/87300910-a6cda180-c549-11ea-9d34-c3ab931032ff.gif)


* **[Optional]** If you don't have devices, you can use [bHapticsVisualizer] for checking current haptic patterns. 

[bHapticsVisualizer] located at `Assets/Bhaptics/SDK/Prefabs`

![img](https://user-images.githubusercontent.com/1837913/87301232-29eef780-c54a-11ea-9b73-a745995016b9.gif) 



### 5. Let's add haptic!  (10 min) 
* Add haptic patterns using `HapticSource` 

If you set `play on awake` to true, it will turn on haptic feedback

![img](https://user-images.githubusercontent.com/1837913/87304497-dd0e1f80-c54f-11ea-8eed-00f1ffaf53ea.gif)


* Apply to your script by adding `ONE LINE OF CODE` 
 
```
GetComponent<HapticSource>().Play(); 
```

![img](https://user-images.githubusercontent.com/1837913/87305273-2a3ec100-c551-11ea-8f9c-bf56ec9d5379.gif)


 