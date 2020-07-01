# Setting up UniStorm with Photon PUN 2
UniStorm version 4.2.1 brings included integration with PUN 2. This allows each player to have their own local system that is synced with the host's. This includes the syncing of weather, time, and date. If a host is disconnected, a new host is picked and the synchronization is continued with the new hosts to the existing clients. A demo scene is included that shows a working example of this. 

**Note: Ensure that you have PUN 2 imported in your projects before starting this tutorial.**

## Step 1
First, you will need to make sure you have PUN 2 imported into your projects.

## Step 2
Make sure you have gone through the setup process of PUN 2 and its setup wizard so you can properly connect using their included network examples.

## Step 3 
Import the included UniStorm PUN 2 Integration UnityPackage file located under UniStorm>Network Integration>UnityPackages>UniStorm PUN 2 Integration.

## Step 4
Open the UniStorm Network PUN 2 Example scene located under UniStorm>Network Integration>UniStorm PUN 2 Integration>Scene.

## Step 5
Test the scene out to ensure everything is working correctly. "Connecting to Server" should be displayed for a few seconds before a player is created along with a UniStorm Prefab. By default, the UniStorm Menu is enabled to control UniStorm's time of day and weather. This option will only work for the host player. To disable this feature, go to Camera & Player Settings tab within the UniStorm Network System prefab.

## Step 6
Refer to the setup within this scene for integrating UniStorm with custom character controllers and scenes. In order for everything to work correctly, a UniStormNetworkSync script is required to be on all players. A "Lobby" camera name is also needed so there's always at least 1 camera in the scene. However, this can be modified as needed. The UniStorm Photon Manager is responsible for spawning the UniStorm Network Player prefab. If you wish to spawn your own player, your player prefab must be located in a Resources folder. 