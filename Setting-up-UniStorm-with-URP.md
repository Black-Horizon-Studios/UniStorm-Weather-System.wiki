With UniStorm 5.1.0, URP support has been added through an included UnityPackage file located under UniStorm Weather System>URP Support>UniStorm URP Support. 

**IMPORTANT:** Ensure you are using the 5.2.0 version of UniStorm as it includes important bug fixes related to URP.

**Note: Before proceeding, ensure your Unity version is 2019.4.9 or greater and that you have backed up your project.**

## Step 1
The first thing you should do is backup your projects. This is always recommended. Also, ensure that you are using Unity version is 2019.4.9 or greater.

# Step 2
Ensure that you have URP installed. This can be found through the Unity Package Manager which is located Windows>Package Manager within Unity. 

![](https://i.imgur.com/a0wXSeR.png)

## Step 3
Before importing the UniStorm URP UnityPackage, you have to create your own Universal Render Pipeline Asset. If you have already created one, you can skip this step.

To do this, right click within the Project tab and go to **Create>Rendering>Universal Render Pipeline>Pipeline Asset (Forward Renderer)**:

<img src="https://i.imgur.com/pLoyquA.png" width="65%">


If you are using Unity 2021, creating a Pipeline asset is a little different with **Create>Rendering>URP Asset (with Universal Renderer)**:

<img src="https://i.imgur.com/QjY4R0s.png" width="65%">

Ensure that you then assign the newly created URP Asset to Graphic Scriptable Render Pipeline Settings. This can be found within Unity by going to Edit>Project Settings>Graphics. This should be the asset that does not have _Render within its name.

![](https://i.imgur.com/y8pETmL.png)

![](https://i.imgur.com/YazMF1A.png)

Lastly, if you are using Unity 2021, ensure that you also set Intermediate Texture to Always. This will allow the added Render Features to be visible.

![](https://i.imgur.com/7gPXNmh.png)

## Step 4
Find the UnityPackage located under UniStorm Weather System>URP Support>UniStorm URP Support and import it into your current project (You can import by double clicking the UniStorm URP Support UnityPackage file within Unity).

This will update several scripts and shaders to be URP compatible, add some new scripts, and add certain image effects to your Pipeline Asset.

If you do not see the UniStorm URP Support UnityPackage file or folder, ensure that are have updated to UniStorm version 5.1.0 and that you are using Unity 2019.4.9 or higher.

**Note: (Unity 2020.3 (LTS) and Unity 2021 Only) Due to a current bug (that's in the process of being fixed), when importing the URP Support UnityPackage, uncheck the UniStorm Weather System>Materials>_Celestial_ and UniStorm Weather System>Materials>_Clouds_ folders before pressing the Import button.**

**If you have already imported the URP Support UnityPackage, you can reimport UniStorm from the Package Manager and only reimport the UniStorm Weather System>Materials>Celestial and UniStorm Weather System>Materials>Clouds folders.**

![](https://i.imgur.com/IWdESYq.png)

## Step 5
This should automatically setup everything to have UniStorm be URP compatible and add a new scene called URP Demo Scene (located under UniStorm Weather System>URP Support>Scene) so users can test it out. This should also make all custom UniStorm systems (UniStorm systems in user's custom scenes) work with URP. 

![](https://i.imgur.com/ObfIsCH.png)

NOTES: 
* The previous scenes will not be fully URP compatible as they will be missing the terrain URP material. To fix this, simply apply the URP Terrain material to the terrain.
* If your screen becomes black, reload the scene.
* UniStorm's Global Weather shaders are not compatible with URP.
* If your sun or clouds are not visible after you have completed all steps, ensure you are using the most recent version of UniStorm as this issue was addressed with the 5.1.**1** version of UniStorm.