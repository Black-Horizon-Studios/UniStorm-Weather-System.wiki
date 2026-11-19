## Users Updating from a Previous Version when using URP 
Below is a tutorial video on how to update UniStorm from a previous version when using URP.
[![Watch the video](https://img.youtube.com/vi/zVJDdTD3r1I/hqdefault.jpg)](https://www.youtube.com/watch?v=zVJDdTD3r1I)

## Setting up UniStorm with URP
Below is a tutorial video on how to setup UniStorm with URP
[![Watch the video](https://img.youtube.com/vi/sBOCZJqCLnI/hqdefault.jpg)](https://www.youtube.com/watch?v=sBOCZJqCLnI)



NOTES: 
* If you cannot see the UniStorm clouds, when using URP, ensure you have added UniStorm's Renderer Features using Window>UniStorm>Add URP Renderer Features and that your Cloud Renderer Feature is enabled.
* UniStorm's Global Weather shaders are not compatible with URP.
* If you receive the following error after updating and you are using URP, you need to import the UniStorm URP Support UnityPackage: `AddNecessaryRendererFeatures.cs(52,32): error CS1061: 'UniStormSystem' does not contain a definition for 'urpForwardRendererData' and no accessible extension method 'urpForwardRendererData' accepting a first argument of type 'UniStormSystem' could be found (are you missing a using directive or an assembly reference?)`