**UniStorm's documentation is being transferred from Google Docs to here, on GitHub. This transition shouldn't take more than a couple of days so the documentation and guides may not be fully up to date. This will allow much more organized documentation and tutorials.**

# The UniStorm Editor
UniStorm's Editor is self-documented so everything is explained right from within the editor via tooltips. Tooltips can become visible by hovering over the desired setting as demonstrated below. 

**Note:** This is why the UniStorm Wiki does not cover every individual UniStorm Editor settings. It will instead cover features that may need further clarification with tutorials.

![](https://i.imgur.com/AlUE1is.png)

UniStorm's Editor is categorized into 5 tabs; Player & Camera, Time, Weather, Celestial, and Settings. Each of these categories has a description to briefly explain what settings they offer. Below you will find guides that cover some of these feature more in-depth. 

## Proper Lighting
Before you start diving into all of the settings and color options UniStorm has to offer, it is highly recommended that you use Linear Color Space. This allows for the most accurate lighting and shading. When switching between Linear and Gamma Color, your lighting intensities and colors may need to be adjusted so it's important to know which Color Space you will be using before you spend too much time adjusting UniStorm's settings. Unity explains this well on their docs here: [https://docs.unity3d.com/Manual/LinearRendering-LinearOrGammaWorkflow.html](https://docs.unity3d.com/Manual/LinearRendering-LinearOrGammaWorkflow.html)

Linear Color Space can be enabled by going to Edit>Project Settings>Player>Other Settings.

![](https://i.imgur.com/HTYYAUZ.png)

Below you can see the differences between Linear and Gamma Color Space. Linear offers better light fall-off and can handle brightness better without being too bright or washed out. The same concept applies to everything UniStorm lights.

![https://i.imgur.com/bVfzBOE.jpg](https://i.imgur.com/bVfzBOE.jpg)
###### Infinite 3D Head Scan by Lee Perry-Smith, licensed under a Creative Commons Attribution 3.0 Unported License (available from www.ir-ltd.net)

## Adjusting a Color Gradient
UniStorm uses Gradients to control a setting's color for each time of day. Each of the elements below controls the color for each time of day. The color can be changed by selecting the element you want to change and clicking colored rectangle to the right of this setting that says Color.

![](https://i.imgur.com/TXPGjBi.png)

These elements control the color for day. 

![](https://i.imgur.com/oX6PZQX.png)

These control elements control the color for evening. 

![](https://i.imgur.com/bMfINWh.png)

These control elements control the color for night. 

![](https://i.imgur.com/KOEBgyk.png)

# Camera & Player Settings Tab
The Camera & Player tab is where you can set the player and camera UniStorm will use.

![](https://i.imgur.com/Xhcg01y.png)

## Setting up a Player with UniStorm
If you haven't already done so, you can add a UniStorm system to your scene by going to Window>UniStorm and select your preferred version of UniStorm (at the top of Unity). Your default choices are Desktop, VR, and Mobile. This will add a UniStorm System prefab to your scene, which is the same system from the demo scenes. It has 25 weather types each with their own unique particle effects, sounds, and/or settings. Once this is created, you will need to add your player to the system. If needed, please refer to the video below for a tutorial on setting up your player. It only takes a few seconds to do.

**Note:** If you haven't already done so, it is recommended that you set your Color Space to Linear as explained here: [https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/The-UniStorm-Editor#proper-lighting](https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/The-UniStorm-Editor#proper-lighting)

<a href="https://www.youtube.com/watch?v=NPM2J01ca2o" rel="some text">![Foo](https://i.imgur.com/77qVDU2.png)</a>

# UniStorm Time Management Tab
UniStorm's time system tracks minutes, hours, days, and years with accurate calculations of dates and days of the week. It also has options to generate sounds and music for each time of day based on the audio clips set within the Time of Day Sound and Music lists.

![](https://i.imgur.com/MTouxDi.png)

## Disabling the Time
If you want the time to remain static and never change, you can set the Time Flow to false. 

![](https://i.imgur.com/vDNK7DM.png)

## Using Real-World Time
If you want UniStorm to use the current time, according to the computer or device, you can enable Use Real-World Time. This will also make UniStorm use the current date. Weather generation, if enabled, will be calculated as normal using the Precipitation Odds setting located within the Weather tab.

![](https://i.imgur.com/ztdh04t.png)

# Weather Management Tab
UniStorm's Weather Management tab holds all cloud, fog, and weather related settings.

![](https://i.imgur.com/bovTAbL.png)

## Cloud Shadows
UniStorm's cloud shadows match the current cloud cover and cloud formations for added realism and visual quality. This works with a screen space image effect that is applied automatically to your UniStorm camera. It can be enabled by setting the Cloud Shadows to Enabled. When Cloud Shadows are enabled, an additional option will open allowing you to control the resolution the cloud shadows image effect will use.

![](https://i.imgur.com/zUMeEU9.png)

<img src="https://i.imgur.com/siCPTNA.png" alt="drawing" width="500"/>

## Switching Between Volumetric and 2D Clouds
UniStorm has two cloud types, volumetric and 2D. These can be changed within the UniStorm Editor under the Weather tab within the Cloud Settings. Volumetric clouds look better and more realistic, but use more performance. 2D clouds use less performance, but don't look as realistic. You can use whichever suits your project's needs.

![](https://i.imgur.com/oCiOgY6.png)

### 2D Clouds
![](https://i.imgur.com/Z7tJXi3.png)

### Volumetric Clouds
![](https://i.imgur.com/twFAkuu.png)

# Celestial Settings Tab
UniStorm's Celestial Settings tab holds all settings related to the Sun, Moon, and Atmosphere.

![](https://i.imgur.com/LIwg3gv.png)

# Settings Tab
UniStorm's Settings tab allows you to import and export UniStorm Profile objects as well as control the Platform Type presets.

![](https://i.imgur.com/BB8xQW5.png)

## Importing or Exporting a UniStorm Profile
UniStorm Profile Management allows users to import the settings from the currently applied UniStorm Profile. This will overwrite all of your UniStorm color values as well as the Sun and Moon Intensity curves. Users can create as many UniStorm Profiles as needed. These can be useful for testing multiple kinds of lighting, colors, and settings without having to manually apply them with each UniStorm System.

## Importing a UniStorm Profile
### Step 1 
Go to the Settings tab within the UniStorm Editor. Here, you will see a slot to apply a UniStorm Profile object. A UniStorm Profile is a scriptableobject that stores UniStorm’s color and light intensity variables. There are 3 included UniStorm Profiles with UniStorm; UniStorm Profile (Standard), UniStorm Profile (Darker Nights), and UniStorm Profile (Black Nights). Of course, custom UniStorm Profiles can be used as well. Assign the UniStorm Profile you would like to import to the UniStorm Profile slot.
![https://i.imgur.com/UYU7uu3.png](https://i.imgur.com/UYU7uu3.png)

### Step 2
Press the “Import Profile” button to import the settings from the UniStorm Profile slot. This will import all settings from the UniStorm Profile in the UniStorm Profile slot. After the progress bar has finished, you will get a confirmation message that everything imported successfully. All the proper settings from the UniStorm Profile should now be applied to your UniStorm system. Note: This process cannot be undone so it is recommended that you have a backup UniStorm Profile of your original settings.

![https://i.imgur.com/1kRM6pn.gif](https://i.imgur.com/1kRM6pn.gif)

## Exporting a UniStorm Profile
### Step 1 
Go to the Settings tab within the UniStorm Editor. Here, you will see a button called “Export Profile”. Press this button to export your current UniStorm settings to an asset file. This will open up a save menu for you to pick a location to save your UniStorm Profile. After pressing the “Save” button, your UniStorm settings will be saved to an asset file that UniStorm will see as a UniStorm Profile. You can use this UniStorm Profile to import settings to another UniStorm system, if desired.

![https://i.imgur.com/JZ3HObG.png](https://i.imgur.com/JZ3HObG.png)