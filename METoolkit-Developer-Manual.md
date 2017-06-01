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

### Functionalities

SceneAnchorController provides the following functions:
* Manage the spatial scenes scanned by HoloLens.
* Manage the spatial anchor, WorldAnchor, including creation, modification, deletion, storage, etc.
* Include a set of user interfaces to operate spatial anchors where users can adjust the position and angle of each Anchor by gesture.
* Anchor upload and download (through the workstation).

> Note that HoloLens can use the raw WorldAnchors and other devices need to simulate the anchor.

Next, let us create our first demo app following the procedures below.

### Prepare Your Project

1. Create a Unity project and set it up accordingly for HoloLens apps (refer to doc "[Holograms 101E](https://developer.microsoft.com/en-us/windows/mixed-reality/holograms_101e "Holograms 101E")" by Microsoft).
2. Create three objects: Cube, Sphere, Cylinder, and place them in a position where the camera can capture.
3. Set up METoolkit modules (refer to the ME-HoloEntrance instructions in the previous section).
4. Confirm to check Anchor, Input and Cursor Modules in HoloEntrance.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26660808/039b6628-46ad-11e7-926d-03080e78ebd7.png" width="250">
</p>

### Prameters

In the Hierachy View, find **MEHolo/AnchorManager** object and choose it, and you will see the following panel in the Inspector View. Leave the parameters as defaults, later in this section you will get to know their meanings and then adjust them accordingly.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26660962/f8ae44e6-46ad-11e7-8a20-782b4fc42eb2.png" width="500">
</p>

### Setting up Anchor

1. Choose an Anchor Object (such as Cube) you want to add, and then add "**AnchorDefinition**" in the Inspector Panel.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26661436/4855bf40-46b0-11e7-8b58-ab70794a3307.png" width="250">
</p>

2. Enter a name for the Anchor.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26661439/4abcac26-46b0-11e7-89a4-c9edbd670cb5.png" width="320">
</p>

3. Choose the object in the scene and you will see a blue **bounds** which indicates the Anchor scope. By dragging the ball handles, you can change the size of the bounds.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/7636848/26661440/4beae40a-46b0-11e7-90c8-e0cbb1e0f52e.png" width="320">
</p>

> Note: the size of the bounds is only used for showing the Anchor when it is moved. It has no practical significance and can be set according to your preferences.

4. Now the Anchor of one object is set, please set the Anchors of the other two objects yourself with the same procedures.

### Write a Test Demo

1. Create an object of name "**App**" in Hierarchy view.
2. Add a new module with name "**SceneAnchorSample**" and save.
3. Open the "**SceneAnchorSample**" module to add the following codes:

```C#
using System.Collections;
using UnityEngine;
using DataMesh.AR;
using DataMesh.AR.Anchor;
using DataMesh.AR.Interactive;

public class SceneAnchorSample : MonoBehaviour
{
    private MultiInputManager inputManager;

    void Start ()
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
        inputManager = MultiInputManager.Instance;
        inputManager.cbTap += OnTap;
    }
	
    private void OnTap(int count)
    {
        inputManager.cbTap -= OnTap;

        SceneAnchorController.Instance.cbAnchorControlFinish = ModifyAnchorFinish;
        SceneAnchorController.Instance.TurnOn();
    }

    private void ModifyAnchorFinish()
    {
        SceneAnchorController.Instance.TurnOff();
        inputManager.cbTap += OnTap;
    }
}
```

## Multi-Input Manager Module

## Speech Manager Module

## Cursor Module

## BlockMenu Module

## Collaboration Module

## Live Controller Module

## Configuration Files
