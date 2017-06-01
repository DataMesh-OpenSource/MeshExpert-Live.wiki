## Project Environment
* **Jam in starting program of Unity**

a) If it is Windows10, please check whether you have opened “Developer Model”.If it is not “Developer Model”, and the project includes HoloLensInputModule, it will result in jam when starting it in Editor Environment.
* **The position of the object in HoloLens and the preliminarily set one are not commensurate after starting.**

b) Check whether the main camera is position to be (0,0,0). If its initial position is not (0,0,0), it will result in shewing of the object’s position in HoloLens.
## Unity App Release
*  **What if the released app is terribly wrong?**

a) Check whether Scene that has been chosen when releasing is right.
* **What if compiling of app is displayed as wrong when it is released to HoloLens but right in Unity?**

b) It is usually because of code or bank to be used are not in commensurate with the requirements of UWP Project. For instance, if using class or method not supported by UWP, please remove contents not supported and then repeat compiling.






