**IMPORTANT FOR USERS UPDATING FROM A PREVIOUS VERSION:** URP users who are updating from a previous version need to import the 5.5.0 update from the Unity Package Manager **then** import the **UniStorm URP Support** UnityPackage (**not** the Render Graph or Compatibility Mode versions - these can be removed). 

If you do not import the UniStorm URP Support package after updating, you will receive the following error. This can be fixed by importing the **UniStorm URP Support** UnityPackage after updating.

`AddNecessaryRendererFeatures.cs(52,32): error CS1061: 'UniStormSystem' does not contain a definition for 'urpForwardRendererData' and no accessible extension method 'urpForwardRendererData' accepting a first argument of type 'UniStormSystem' could be found (are you missing a using directive or an assembly reference?)`

**IMPORTANT:** Ensure you are using the 5.5.0 (or higher) version of UniStorm as it includes important bug fixes related to URP.

**Note:** Before proceeding, ensure your Unity version is 6.0 or greater and that you have backed up your project.

## Step 1
**IMPORTANT:** Ensure you are using the 5.5.0 (or higher) version of UniStorm as it includes important bug fixes related to URP. If you haven't created your Pipeline Asset, see Unity's tutorial on how to do so here: [https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/configuring-universalrp-for-use.html](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/configuring-universalrp-for-use.html)

Find the UnityPackage located under UniStorm Weather System>URP Support>UniStorm URP Support and import it into your current project (You can import by double clicking the UniStorm URP Support UnityPackage file within Unity).

If you do not see the UniStorm URP Support UnityPackage files or folder, ensure that are have updated to the newest version of UniStorm and that you are using Unity 6.0 or higher.

**Note:** UniStorm no longer supports Compatibility Mode as it has been deprecated by Unity. 

**Warning:** Do not use the UniStorm URP Support (Compatibility Mode Support) or UniStorm URP Support (Render Graph Support) UnityPackages. These are the old versions and are no longer used (and you can delete them). Ensure you importing UniStorm URP Support.

![](https://imgur.com/QEWr8Mj.png)

## Step 2
Once everything has finished importing, and you have created and assigned a Universal Render Pipeline Asset, you can go to Window>UniStorm>Add URP Renderer Features. This should automatically add the needed Renderer Features to your Universal Render Pipeline Asset.

![](https://i.imgur.com/qnxTC6t.png)

![](https://i.imgur.com/LAOnqHa.png)

## Step 3
You can now test the newly added URP located under UniStorm Weather System>URP Support>Scene. All scenes the Scenes folder are also updated to be compatible with URP.

![](https://i.imgur.com/ObfIsCH.png)


NOTES: 
* The previous scenes will not be fully URP compatible as they will be missing the terrain URP material. To fix this, simply apply the URP Terrain material to the terrain.
* If your screen becomes black, ensure you are using the most recent version of UniStorm as this is a bug that has been fixed.
* If you cannot see the UniStorm clouds, when using URP, ensure you have added UniStorm's Renderer Features using Window>UniStorm>Add URP Renderer Features
* UniStorm's Global Weather shaders are not compatible with URP.
* If you receive the following error after updating, you need to import the UniStorm URP Support UnityPackage: `AddNecessaryRendererFeatures.cs(52,32): error CS1061: 'UniStormSystem' does not contain a definition for 'urpForwardRendererData' and no accessible extension method 'urpForwardRendererData' accepting a first argument of type 'UniStormSystem' could be found (are you missing a using directive or an assembly reference?)`