## Integrated Entrypoint

Through an integrated entrypoint provided by METoolkit, users are able to import and integrate all the METoolkit modules to apps at once just by dragging them to the scene.

### Preparing for Use

1. Import METoolkit to Unity Project.
2. Go to folder **"DataMesh/ARModule/Entrence/"** and drag MEHoloEntrance bundle into Unity scenes.
3. Choose MEHoloEntrance in the scene and click **"Create All MEHolo Module"** button on Inspector Panel.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26624483/969b2aba-4623-11e7-90b3-ba3cada24aba.png" height="200">
</p>

4. MEHolo objects will be automatically generated in the scene, which includes all the modules in Toolkit.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26624496/a1a00f34-4623-11e7-865c-c36f8eb30768.png" height="200">
</p>

### Choose Modules

1. After MEHolo being created, click MEHoloEntrance object again to see the Inspector Panel, and you will see the contents have been updated.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26625025/7330e036-4625-11e7-8024-9fa691d44e9a.png" height="130">
</p>

2. Here you can choose what modules to use, and uncheck those you don't need.
3. **NOTE:** there are module dependencies such that the use of some modules demands some other modules to be present. For instance, when Live module is checked, Anchor and Input modules will be checked automatically and can not be unchecked.
4. As for the detailed usage of these modules, please refer to their corresponding instructions later in this section.

### Code Integration

MEHoloEntrance will automatically run and initialize after the app started. But before initialization, the system is not ready for use. Therefore, developers should check the 'HasInit' property in code and wait until its value turned to 'true' before any other operations.

Demo codes are as follows:

```C#
using System.Collections;
using UnityEngine;
using DataMesh.AR;
public class MainApp : MonoBehaviour
{
    // Use this method to initialize
    void Start()
    {
        StartCoroutine(WaitForInit());
    }

    private IEnumerator WaitForInit()
    {
        MEHoloEntrance entrance = MEHoloEntrance.Instance;
        while (!entrance.HasInit)
        {
            yield return null;
        }
        // Todo: Begin your logic
    }
}
```


## WorldAnchor Controller Module

## Multi-Input Manager Module

## Speech Manager Module

## Cursor Module

## BlockMenu Module

## Collaboration Module

## Live Controller Module

## Configuration Files
