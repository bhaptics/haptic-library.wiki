### 1. What you need before you start.
* bHaptics Plugin: https://assetstore.unity.com/packages/tools/integration/bhaptics-haptic-plugin-76647 (Tested with 1.4.12)
* AVProVideo : https://assetstore.unity.com/packages/tools/video/avpro-video-56355 (Tested with 1.10.1)



### 2. How to generate haptic file(tact file). 
* By using the [bHaptics Designer](https://designer2.bhaptics.com/), you can sync the video clip with bHaptics haptic devices as below.
![image](https://user-images.githubusercontent.com/1837913/74002512-a6394980-49b2-11ea-92bf-2b00a3af8c23.png)

* For more tutorial, please check [here](https://www.youtube.com/watch?v=Pyq9GHdchzc). (sorry for outdated tutorial) 

### 3. Sync the haptic file with video in Unity 
* Import BhapticsAVProVideoExample.unitypackage (Located at /Assets/bHapticsManager/Examples/ExamplePackages/BhapticsAVProVideoExample.unitypackage)
* Sample Scene: bHapticsAVProVideo.unity (Located at Assets/bHaptics/AVProVideoSample/Scenes/bHapticsAVProVideo.unity)
* In your existing project, 
  * 3.1 Add [bHapticsManager] Prefab 
![image](https://user-images.githubusercontent.com/1837913/74003749-0c27d000-49b7-11ea-9c53-84e05f707744.png)

  * 3.2 Add BhapticsAVProVideo.cs to your MediaPlayer GameObject and setup TactSource as below
![image](https://user-images.githubusercontent.com/1837913/74003834-53ae5c00-49b7-11ea-8504-4625ed2c48f8.png)
  * 3.3 Now everything is done!




