### Can I find out through the api which devices are connected? Couldn't find that so far.

```
BhapticsManager.GetHaptic().IsActive(PositionType pos);
```

* https://github.com/bhaptics/haptic-library/blob/master/samples/unity-plugin/Assets/Bhaptics/SDK/Scripts/IHaptic.cs


###  Is there an easy way to mirror a pattern? I see lots of files for the left side only.

```
// For the devices(Arm, Foot, Hand) like Left/Right, you can use 
BhapticsManager.GetHaptic().RegisterTactFileStrReflected(string str, string tactFileStr);

// For the vest you can your rotation option (offsetX)  
BhapticsManager.GetHaptic().SubmitRegistered(
            string key,
            string altKey,
            RotationOption rOption,
            ScaleOption sOption);
```

* Using TactClip is easier way. When using tact file, duplicate the file and check isReflect or change angleX to reflect.

![image](https://user-images.githubusercontent.com/1837913/103994397-4b1f6080-51da-11eb-9b61-8f6c9ba86c3f.png)

![image](https://user-images.githubusercontent.com/1837913/103994467-668a6b80-51da-11eb-8b78-8f1828cd7b64.png)


### Can I define patterns programmatically / procedurally?
* you'll need to use coroutine with 
```
BhapticsManager.GetHaptic().Submit(string key, PositionType position, List<DotPoint> points, int durationMillis)
BhapticsManager.GetHaptic().Submit(string key, PositionType position, List<PathPoint> points, int durationMillis)
```