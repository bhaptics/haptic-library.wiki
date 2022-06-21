# Generating dynamic haptic patterns from the haptic pattern files. (TactSuit)

* Video Tutorial: https://www.youtube.com/watch?v=C7ysf4mKWqQ

* By changing the option in the inspector, a dynamic haptic pattern is generated.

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
* The scene files are located at `Assets/Bhaptics/SDK/Examples/Scenes/2. Demo Shooter.unity`
* Demo Shooter is an FPS sample showing how to use bHaptics SDK. 
  
![img](https://user-images.githubusercontent.com/1837913/87398836-73465200-c5f1-11ea-981e-d4f4448b30ae.gif)

* In the scene, it uses two scripts `HapticSender.cs` and `HapticReceiver.cs`

### HapticSender
* This script is to define haptic patterns, and it can be used in the Player's scripts, Weapons scripts, or bullet's scripts. 
![image](https://user-images.githubusercontent.com/1837913/87411263-6da53800-c602-11ea-9134-a7b7b4106456.png)

### HapticReceiver
* This script is to define actual target location such as head, body or arms, a collider should be located in the sample script. 

![image](https://user-images.githubusercontent.com/1837913/87412492-11431800-c604-11ea-94c9-740eacf73151.png)

### For raycast shooting
* BhapticsCharacterController.cs
* For raycast shooting, it checks HapticReceiver while shooting. 

```c#

if (Physics.Raycast(ray, out raycastHit, length))
{
    var detect = raycastHit.collider.gameObject.GetComponent<HapticReceiver>();
    var pos = PositionTag.Default;

    if (detect == null)
    {
        ///// THIS IS ONLY FOR DEMO CASE.
        var custom = raycastHit.collider.gameObject.GetComponent<BhapticsCustomTactReceiver>();
        if (custom != null)
        {
            custom.ReflectHandle(raycastHit.point, tactSender);
            return;
        }
    }
    else
    {
        pos = detect.PositionTag;
    }


    if (tactSender != null)
    {
        tactSender.Play(pos, raycastHit);
    }
}
```


### Bullet based shooting
* BhapticsCharacterController.cs

```c#
var bullet = (GameObject)Instantiate(bulletPrefab, shootingPoint.transform.position, shootingPoint.transform.rotation);
bullet.GetComponent<Rigidbody>().velocity = shootingPoint.forward * 10f;

Destroy(bullet, 5f);
```





