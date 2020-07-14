# Generating dynamic haptic patterns from the haptic pattern files. (Tactot)

* By changing the option in the inspector, dynamic haptic pattern is generated.

![image](https://user-images.githubusercontent.com/1837913/87404336-f9b26200-c5f8-11ea-9098-8b796ba3ac11.png)

![img](https://user-images.githubusercontent.com/1837913/87401115-b1914080-c5f4-11ea-959b-f09bdcd3d8b0.gif)


* In the script, you can do as below.

```c#
using Bhaptics.Tact.Unity;
using UnityEngine;

public class RotationalExample : MonoBehaviour
{
    [Range(0.2f, 5f)]
    public float intensity = 1f;
    [Range(0.2f, 5f)]
    public float duration = 1f;

    [Range(0, 360f)]
    public float angleX;
    [Range(-0.5f, 0.5f)]
    public float offsetY;

    public VestHapticClip clip;


    public void Play()
    {
        if (clip != null)
        {
            clip.Play(intensity, duration, angleX, offsetY);
        }
    }
}


```

* Simple mathematics to calculate the angleX and offsetY can be done as below. 
```c#
  var angle = BhapticsUtils.Angle(targetDir, targetForward);
  var offsetY = (contactPos.y - targetPos.y) / targetHeight;
```


# Demo Shooter Example
* The scene files is located at `Assets/Bhaptics/SDK/Examples/Scenes/2. Demo Shooter.unity`
* Demo Shooter is FPS sample showing how to use bHaptics SDK. 
  
![img](https://user-images.githubusercontent.com/1837913/87398836-73465200-c5f1-11ea-981e-d4f4448b30ae.gif)

### For raycast shooting




### Bullet based shooting






