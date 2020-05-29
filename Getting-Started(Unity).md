# 1 hour Application Guide 


## 1. Download bHaptics player and connect the gears (5min) 
* https://www.bhaptics.com/support/quickstart/ 


## 2. Download and import SDK (5min) 
* https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647
![image](https://user-images.githubusercontent.com/1837913/83231392-621ebe80-a1c6-11ea-91f1-6c10db4c417e.png)

## 3. Add [bHaptics Manager] Prefab (4min) 

Add the [bHaptics Manager] Prefab to your scene. 

[bHaptics Manager] is located in Assets/bHapticsManager/Prefabs 

![img](https://user-images.githubusercontent.com/1837913/83231957-4cf65f80-a1c7-11ea-946c-3bdd8d65d4d3.gif)


## 4. Add TactSource  (5min) 

Add TactSource to the GameObject in the inspector 
You can select FeedbackType in the inspector 

 

5.1 FeedbackType(DotMode, PathMode) [10min] 

Specify position, motors to be vibrated and duration in milliseconds. 

![image](https://user-images.githubusercontent.com/1837913/83230260-71047180-a1c4-11ea-9a74-d52630d0eb19.png)

 

5.2 FeedbackType(TactFile) [10min] 

Specify tact file(generated from bHaptics Designer) 

Duration Multiplier: change duration of haptic feedback dynamically. 

Intensity Multiplier: change intensity of haptic feedback dynamically. 

Angle(X) and Offset(Y): change location of haptic feedback dynamically. 
This allows you to make only one tact file effect and then reuse it at any location. 
Only for the Tactot. 

image 

 

Apply to your script by adding ``ONE LINE OF CODE`` (1min) 

 
```
GetComponent<TactSource>().Play(); 
```
 
## Download and Select sample haptic files (15 min)  
* Download haptic patterns example files containing over 200 haptic patterns. 
* Select and Download the best patterns for your game. 

https://codeload.github.com/bhaptics/haptic-guide/zip/master 


If you still can’t find best haptic patterns from the library, you can click and drag to make your own pattern using bHaptics designer.  

    Link https://designer.bhaptics.com/ 

    Tutorial https://youtu.be/Pyq9GHdchzc 

 