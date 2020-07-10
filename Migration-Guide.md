### Delete BhapticsManager/, except haptic patterns. 

### 



```
// AS IS
BhapticsManager.HapticPlayer.IsActive(Bhaptics.Tact.PositionType.Head);


// TO BE
BhapticsManager.GetHaptic().IsActive(Bhaptics.Tact.PositionType.Head);

```
