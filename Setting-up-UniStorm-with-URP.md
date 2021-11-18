**(Coming Soon)** UniStorm now supports URP through an included UnityPackage file located under UniStorm Weather System>URP Support>UniStorm URP Support. 

**Note: Before importing, ensure your Unity version is 2019.4 or greater.**

## Step 1
The first thing you should do is backup your projects. This is always recommended.

## Step 2
Before importing the UniStorm URP UnityPackage, you have to create your own Universal Render Pipeline Asset. If you have already created one, you can skip this step.

To do this, right click within the Project tab and go to **Create>Rendering>Universal Render Pipeline>Pipeline Asset (Forward Renderer)**:

![](https://i.imgur.com/pLoyquA.png)

## Step 3
Find the UnityPackage located under UniStorm Weather System>URP Support>UniStorm URP Support and import it into your current project. This will update several scripts and shaders to be URP compatible as well as add some new scripts.

![](https://i.imgur.com/IWdESYq.png)

## Step 4
This should automatically setup everything to have UniStorm be URP compatible and add a new scene called URP Demo Scene (located under UniStorm Weather System>URP Support>Scene) so users can test it out. This should also make all custom UniStorm systems (UniStorm systems in user's custom scenes) work with URP.

![](https://i.imgur.com/ObfIsCH.png)