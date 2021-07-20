# 30 minutes Application Guide


## 1. Download bHaptics player and connect the gears (5min)
* https://www.bhaptics.com/support/download


## 2. Download and import SDK (5min)
* https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647

![gif](https://user-images.githubusercontent.com/1837913/83234913-06573400-a1cc-11ea-844d-33e43e9a505c.gif)

## 3. Add [bHaptics] Prefab (5min)

Add the [bHaptics] Prefab to your scene.

[bHaptics] is located in Assets/Bhaptics/SDK/Prefabs

![1](https://user-images.githubusercontent.com/1837913/126298907-227006a5-523f-4f00-b752-1326929643a6.gif)



## 4. Add HapticSource  (5min)
* Add TactSource to the GameObject in the inspector
* Then select the HapticClip you want to use.

![2](https://user-images.githubusercontent.com/1837913/126299984-61edd27f-d14e-4bf3-907b-dfe6c7a645b1.gif)

* You can test HapticClip files in the inspector. (in Assets/Bhaptics/HapticPatterns )

![3](https://user-images.githubusercontent.com/1837913/126300780-2936d36e-5cce-4a87-93e7-d5018d80da3e.gif)

* You can find over 200 different haptic feedback files/patterns [here](https://codeload.github.com/bhaptics/haptic-guide/zip/master).
  `Or` you can make your own pattern using bHaptics designer.

```
Designer https://designer.bhaptics.com
Tutorial for designer https://youtu.be/Pyq9GHdchzc
```


## 5. Apply to your script by adding ``ONE LINE OF CODE`` (10min)

```
GetComponent<HapticSource>().Play(); 
```
![4](https://user-images.githubusercontent.com/1837913/126302307-d9185014-f0f0-4773-b641-bbe97a7c68b9.gif)


