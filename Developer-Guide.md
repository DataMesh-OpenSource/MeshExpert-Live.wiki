## Overview

This guide walks you through the process of building your one-stop app using ME-Live!. The ME-Live! is composed of two main products: MeshExpert Suite and [METoolkit](https://github.com/DataMesh-OpenSource/MeshExpert-Live/wiki/Developer-Guide/_edit#app-development-with-metoolkit).

MeshExpert Suite provides you with a way to use amazing features of ME-Live!, like the following:
    
+ Uploading resources synchronously
+ Multi-device graphic collaboration
+ App installation and management

METoolkit provides not only multiple APIs could be used to communicate with MeshExpert, but also common modules. METoolkit will give you an idea of how things are working internally, which helps you to design and develop your own collaborated application.

> This chapter will introduce details about how to use ME Live! to conduct one-stop app development, adjustment, installation, and management. The whole ME Live! is composed of two parts: MeshExpert system suite and METoolkit development tool. MeshExpert is to provide developers with ME Live!  Basic service platform, including synchronously uploading resources, multi- device graphic collaboration and app installation and management; METoolkit provides packaging of the interface which conducts communication with MeshExpert and abstract some public app modules for the convenience of design and development of collaborated apps by users. (remove this paragraph later)

## Development Environment

The ME-Live! development environment, which can be installed as a single module, provides you a set of processes and tools used to help you create product. Following are the prerequisites for installing ME-Live! development evnironment.

> It’s recommended to install a single ME-Live! development environment module. The basic requirements for software and hardware are as follows: (remove this paragraph later)

### Hardware Requirement

> For the convenience of adjusting MR apps in development, developer version must be installed the following hardware: (replace or remove) 

| Device | Quantity | Purpose | Remark |
|:---:|:---:|:---:|:---:|
| Live Workstation host | One set | Install MeshExpert suite and establish Live Workstation | Required |
| Live Rig | One set | Synthesize MR graphic images | Required |
| HoloLens | At least one set | Release MR apps as synchronous terminal adjustment | Required |
| Surface | Optional | Release UWP apps as synchronous terminal adjustment | Optional |
| IPhone/IPad | Optional | Adjust and release IOS VR apps | Optional |
| Android | Optional | Adjust and release Android apps | Optional |

Except MeshExpert system suite, Live Workstation can directly serve as the development environment for the host. It’s recommended to use high-performance desktop host and the basic requirements for hardware are as follows:

| Item | Requirements |
|:---:|:---|
| Cpu | Intel i5/i7 Quad, AMD Ryzen 1600 or higher |
| Memory | >= 8GB |
| Hard disk space | >= 100GB; SSD recommended |

As for Live RIG hardware configuration and installation configuration, please refer to [RIG Installation in Usage Guide for ME Live!](https://github.com/DataMesh-OpenSource/MeshExpert-Live/wiki/Getting-Started#install-the-rig)

Developers can choose Hololens, Surface, IPhone/IPad, Android Phone and the quantity according to specific requirements for apps, but it’s recommended to prepare a Hololens for app adjustment during the development.

### Software Requirement

ME-Live! Development environment can be directly synthesized on Live Workstation host so as to adjust ME Live! apps when using MeshExpert suite.

#### Supported operating systems

Based on 64-digit Windows 10, ME-Live! is not in support of Home Edition version. The requirements for Windows 10 that you can choose are as follows:

| Operating system | Version |
|:---:|:---:|
| Windows 10 Professional | 64-bit, version 1607 or later |
| Windows 10 Enterprise | 64-bit, version 1607 or later |
| Windows 10 Education | 64-bit, version 1607 or later |

#### Unity

Please use Unity 5.5 or later to develop your apps. It’s recommended to use Unity 5.5.1. Please visit Unity Web to download all kinds of it. As for Unity installation and usage, please refer to the corresponding versions in Unity Documentation. 

#### Visual Studio 2015 V3

Use Visual Studio in ME Live! to conduct app development, test, compiling and packaging. If we need to use Visual Studio 2015 Community V3 over, please refer to the requirements of Software Developer Center to download the corresponding app software.

`Remark: it’s required to ensure the latest Windows 10 SDK chosen in Visual Studio 2015 V3 installation. If we cannot directly use Hololens to make an adjustment, we can install Hololens Emulator.`

#### METoolkit

METoolkit is a set of Unity plug-in. It combines MeshExpert API and multiple applied function modules. Based on MeshExpert, Hololens apps can be developed easily through METoolkit.

MeshExpert system suite includes METoolkit package and we can use it as long as we guide it into Unity project.

## App Development with METoolkit

### METoolkit Overview

METoolkit is an ME-DataMix (MeshExpert: DataMix MR Data Integration Platform) client development toolkit and it provides a series of function modules and SDK. Developers find it easy to develop AR apps based on Hololens and integrate them to ME-HoloServer.

METoolkit is a set of development engine based on Unity 3D Platform.  Depending on Unity3D, it is capable of crossing platforms as it is able to run on different platforms such as HoloLens, Surface, iOS, Android, and PC, to meet the needs of developers as much as possible.

`Remark: functions of some platforms, such as WorldAnchors, gestural input, may be invalid on other platforms. Please read the document for each function module carefully.`

### METoolkit Features (original: METollkit function list)

1. MEHoloSDK: SDK connected to ME-HoloServer, please refer to the relevant documents.
2. ARModule: various function modules base on AR, including:
    + MultiInput: comprehensive input module integrating input ways, such as a keyboard, mouse, touch screen and spatial gesture.
    + Speech: speech input module (only Hololens is valid at present).
    + Cursor: AR/VR cursor.
    + BlockMenu: block menu module used for making various menus, especially suitable for AR/VR environment.
    + Anchor：space location module used for setting up one or more WorldAnchors and sharing its location based on ME-HoloServer (only Hololens is valid).
    + Capture&Share: take a picture or make a video and share through ME-HoloServer (only Hololens is valid).
    + Collaboration: Collaboration module through ME-HoloServer’s sending messages. It calls for developers to conduct second development in a way of room.
    + Live!: the module in support of ME-Live!. It includes a complete set of panel controlling ME-Live! and function so that it’s easy to change other AR apps to Live!
    + Utility: offer a series of applied functions.

### Toolkit Structure

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26622530/4e16db64-461d-11e7-8203-f25b5b631179.png" width="500">
<p align="center"><em>METoolkit Structure</em></p>
</p>

### Development Project Setting

#### General Setting

1. Camera is set as Solid Color with its color 0,0,0
2. Camera position is set to be 0,0,0
3. Open Edit->Perject Setting->Quality Panel, subsequently choose all Levels and close "V Sync Count" in at each level.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26622678/c8717432-461d-11e7-81a0-1d61b2f61c51.png" width="500">
<img src="https://cloud.githubusercontent.com/assets/4099195/26622679/cbbffb2c-461d-11e7-92cb-e9d145c5ed43.png" 
width="500">
<p align="center"><em>General Setting</em></p>
</p>

#### PC Standalone Setting

1. Choose Player Setting in BuildSetting and open PC Mac & Linux Standalone.
2. Open Other Setting and change "API Compatibility level" to ".Net 2.0" under Optimization(do not choose Net 20. Subset!)

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26622845/55ac8e2c-461e-11e7-922f-51a7effea618.png" width="500">
<p align="center"><em>PC Standalone Setting</em></p>
</p>

#### Windows Stroe Setting

1. Switch to WindowsStore in BuildSetting
    + Choose Universal 10 in SDK
    + Choose Hololens in Target (for different platforms)
    + Choose D3D in UWP Build Type
    + Choose Build And Run on
    + Make "Unity C# Projects" option checked. (Be sure to check Unity C# Projects)

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26623025/e7518f08-461e-11e7-8a83-1bc7a6ecb436.png" width="500">
<p align="center"><em>Windows Store Setting</em></p>
</p>

2. Open Player Setting and choose Windows Store.
3. Choose VR Support in Other Setting and choose HoloLens.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26623099/346c882e-461f-11e7-9a13-a2966c2f6c5f.png" width="500">
<p align="center"><em>Windows Store Setting</em></p>
</p>

4. Choose Capabilities in Publishing Settings (according to need)

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26623115/45686fd0-461f-11e7-854d-fe1b04b67ce4.png" width="500">
<p align="center"><em>Windows Store Setting</em></p>
</p>

### Start Using METoolkit

> We will use METoolkit to make a simple app so that you can preliminarily know about the core function of Mesh Expert.

#### Ready for Usage

+ Ensure Mesh Expert has been installed in the host and its relevant services have been started.
+ Set up Unity Project and set the scenes according to the requirements of HoloLens (refer to Holograms 101E Document)
+ Establish an object in the scene and set its position as (0, 0, 5)
+ Guide METoolkit to Unity Project
+ Enter DataMesh/ARModule/Entrence/ Catalog and drag MEHoloEntrance that has been made in advance into Unity Scene.
+ Choose MEHoloEntrance in the scene and click “Create All MEHolo Module” Button on Inspector Panel.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26623711/28df32c0-4621-11e7-9c58-41c132bb1ca7.png" width="500">
<p align="center"><em>Create all MEHolo Module</em></p>
</p>

#### Coding

+ Add an object in the scene and name it as “App”
+ Add a script on the object and name it as “GettingStartedSample.cs”
+ Copy the following codes to the script.

```c#
using System.Collections;
using UnityEngine;
using DataMesh.AR.Network;
using DataMesh.AR;
using MEHoloClient.Entities;

public class GettingStartedSample : MonoBehaviour, IMessageHandler
{
    public GameObject cube;
    private CollaborationManager collaborationManager;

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

        collaborationManager = CollaborationManager.Instance;
        collaborationManager.appId = 9999;
        collaborationManager.roomId = "Room1";
        collaborationManager.serverHost = "192.168.2.50";

        collaborationManager.AddMessageHandler(this);

        SceneObjects roomInitData = new SceneObjects();
        ShowObject obj = new ShowObject(
            "Test", 
            true, 
            GetTransformFloat(cube.transform), 
            null
        );
        roomInitData.ShowObjectDic.Add(obj.show_id, obj);
        collaborationManager.roomInitData = roomInitData;

        collaborationManager.TurnOn();
    }

    private float[] GetTransformFloat(Transform trans)
    {
        float[] rs = new float[6];
        rs[0] = trans.position.x;
        rs[1] = trans.position.y;
        rs[2] = trans.position.z;
        rs[3] = trans.eulerAngles.x;
        rs[4] = trans.eulerAngles.y;
        rs[5] = trans.eulerAngles.z;
        return rs;
    }

    public void DealMessage(SyncProto proto)
    {
        MsgEntry[] messages = proto.sync_msg.msg_entry;
        if (messages == null)
            return;

        for (int i = 0; i < messages.Length; i++)
        {
            MsgEntry msg = messages[i];
            cube.transform.position = new Vector3(msg.pr[0], msg.pr[1], msg.pr[2]);
            cube.transform.eulerAngles = new Vector3(msg.pr[3], msg.pr[4], msg.pr[5]);
        }
    }

    void Update()
    {
        if (collaborationManager != null && collaborationManager.hasEnterRoom)
        {
            MsgEntry entry = new MsgEntry(
                OP_TYPE.UPD, 
                "Test", 
                true, 
                GetTransformFloat(cube.transform), 
                null, 
                null
            );
            collaborationManager.SendMessage(new MsgEntry[1] { entry });
        }
    }
}
```

`Remark: As for IP address marked in red in codes, please change it to IP address of MeshExpert Host.`

#### Object Property Setting

+ Click App in the scene and check its Inspector Panel.
+ Drag Cube in the scene to Cube Property on Panel as demonstrated in the following picture:

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26623909/d198c5f2-4621-11e7-92c8-6594245976af.png" width="500">
<p align="center"><em>Object Property Setting</em></p>
</p>

#### Operational Testing

+ Release apps to Hololens (specific methods are in official software documents)
+ Check HoloLens Wi-Fi setting to ensure the machine in which MeshExpert has been installed and it are in the same LAN.
+ Check MeshExpert Server to ensure its normal starting.
+ Operate apps on Hololens
+ After starting, you will see a cube in front of your eyes.
+ Start apps in Unity and then move or revolve the cube in Scene.

<p align="center">
<img src="https://cloud.githubusercontent.com/assets/4099195/26624011/29ee5596-4622-11e7-95dc-afedabdd64fc.png" width="500">
<p align="center"><em>Cube</em></p>
</p>

+ Check the cube in Hololens and you will see the cube in Unity and it is moving synchronously.
