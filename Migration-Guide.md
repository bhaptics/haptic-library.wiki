# Unity SDK Migration Guide 

(From 1.4.14 to 1.5.0)



### Delete BhapticsManager/, except haptic patterns. 

### 



```
// AS IS
BhapticsManager.HapticPlayer.IsActive(Bhaptics.Tact.PositionType.Head);


// TO BE
BhapticsManager.GetHaptic().IsActive(Bhaptics.Tact.PositionType.Head);

```
