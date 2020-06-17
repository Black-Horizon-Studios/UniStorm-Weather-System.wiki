# Camera & Player Settings

The Camera & Player Settings allow you to control what objects UniStorm uses for its player and camera. Additional options will be displayed depending on which options you enable.

## Get Player at Runtime
Controls whether or not UniStorm will get your player at runtime.  This is useful if your player is instantiated or created at runtime. This will open up additional options for you to choose how your player is found during runtime.
| Setting  | Description |
| ------------- | ------------- |
| Player Tag | The tag UniStorm will search for during runtime to assign as the player object to UniStorm. |
| Camera Tag | The tag UniStorm will search for during runtime to assign as the camera object to UniStorm. |

Get Player at Runtime - Controls whether or not UniStorm will get your player at runtime.  This is useful if your player is instantiated or created at runtime. This will open up additional options for you to choose how your player is found during runtime.
By Tag
Player Tag - The tag UniStorm will search for during runtime to assign as the player object to UniStorm. 
Camera Tag - The tag UniStorm will search for during runtime to assign as the camera object to UniStorm. Your camera’s Far Clipping Plane will be set to 16,000, which is the appropriate distance UniStorm requires in order to see all of the distant objects. 
By Name
Player Name - The name UniStorm will search for during runtime to assign as the player object to UniStorm. 
Camera Name - The name UniStorm will search for during runtime to assign as the camera object to UniStorm. Your camera’s Far Clipping Plane will be set to 16,000, which is the appropriate distance UniStorm requires in order to see all of the distant objects. 
Use Runtime Delay - Controls whether or not UniStorm will wait to initialize until the runtime player has been created and found.
Player Transform - The parent transform your player uses.
Player Camera - The main camera your player uses.
UniStorm Follows Player - Controls whether or not UniStorm will follow your player when using large or infinite terrains.
Use UniStorm Menu - Controls whether UniStorm's UI menu is usable during runtime. This menu allows the ability to control UniStorm's time and weather via a slider and drop down UI. UniStorm’s Menu will be enabled on start. All weather types will automatically be displayed in the Weather Dropdown.
UniStorm Menu Key - Controls which key will enable UniStorm's menu.
