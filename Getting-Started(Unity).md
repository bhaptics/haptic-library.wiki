# 30 minutes Application Guide 


## 1. Download bHaptics player and connect the gears (5min) 
* https://www.bhaptics.com/support/quickstart/ 


## 2. Download and import SDK (5min) 
* https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647

![gif](https://user-images.githubusercontent.com/1837913/83234913-06573400-a1cc-11ea-844d-33e43e9a505c.gif)

## 3. Add [bHaptics Manager] Prefab (5min) 

Add the [bHaptics Manager] Prefab to your scene. 

[bHaptics Manager] is located in Assets/bHapticsManager/Prefabs 

![img](https://user-images.githubusercontent.com/1837913/83231957-4cf65f80-a1c7-11ea-946c-3bdd8d65d4d3.gif)


## 4. Add TactSource  (5min) 
* Add TactSource to the GameObject in the inspector 
* Then select the haptic pattern you want to use. 

![gif](https://user-images.githubusercontent.com/1837913/83233112-30f3bd80-a1c9-11ea-8abe-cc8518e87c55.gif)

* On unity play mode, `Play` button will show up to test haptic patterns. 

![gif](https://user-images.githubusercontent.com/1837913/83233783-330a4c00-a1ca-11ea-9790-f46d215c58c6.gif) 


* If you still can't find the pattern you want, you can download more haptic patterns [here](https://codeload.github.com/bhaptics/haptic-guide/zip/master). 
`Or` you can make your own pattern using bHaptics designer.

```
Designer https://designer.bhaptics.com
Tutorial for designer https://youtu.be/Pyq9GHdchzc
```


## 5. Apply to your script by adding ``ONE LINE OF CODE`` (10min) 
 
```
GetComponent<TactSource>().Play(); 
```

![gif](https://user-images.githubusercontent.com/1837913/83235305-a3b26800-a1cc-11ea-9fcb-721d2f9c9b70.gif)


 