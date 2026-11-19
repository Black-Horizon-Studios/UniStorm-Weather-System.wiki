## IMPORTANT FOR USERS UPDATING FROM A PREVIOUS VERSION 
URP users who are updating from a previous version only need to import the **UniStorm URP Support** UnityPackage from the 5.5.0 update from the Unity Package Manager (**not** the Render Graph or Compatibility Mode versions - these can be removed). 

If you import the whole 5.5.0 update, you will have the following error. This can be fixed by importing the **UniStorm URP Support** UnityPackage after updating to 5.5.0.

`AddNecessaryRendererFeatures.cs(52,32): error CS1061: 'UniStormSystem' does not contain a definition for 'urpForwardRendererData' and no accessible extension method 'urpForwardRendererData' accepting a first argument of type 'UniStormSystem' could be found (are you missing a using directive or an assembly reference?)`

**Note:** Before proceeding, ensure your Unity version is 6.0 or greater and that you have backed up your project.

## Setting up UniStorm with URP
Below is a tutorial video on how to setup UniStorm with URP
[![Watch the video](https://img.youtube.com/vi/sBOCZJqCLnI/hqdefault.jpg)](https://www.youtube.com/watch?v=sBOCZJqCLnI)



NOTES: 
* The previous scenes will not be fully URP compatible as they will be missing the terrain URP material. To fix this, simply apply the URP Terrain material to the terrain.
* If your screen becomes black, ensure you are using the most recent version of UniStorm as this is a bug that has been fixed.
* If you cannot see the UniStorm clouds, when using URP, ensure you have added UniStorm's Renderer Features using Window>UniStorm>Add URP Renderer Features
* UniStorm's Global Weather shaders are not compatible with URP.
* If you receive the following error after updating, you need to import the UniStorm URP Support UnityPackage: `AddNecessaryRendererFeatures.cs(52,32): error CS1061: 'UniStormSystem' does not contain a definition for 'urpForwardRendererData' and no accessible extension method 'urpForwardRendererData' accepting a first argument of type 'UniStormSystem' could be found (are you missing a using directive or an assembly reference?)`