# Adding other your own monitors
OBS supports adding your own monitors with different 3D models. If you do this please give credit to me and this mod.

## Create UI layout
You need to create your own UI layout for the rendertexture that's displayed on your monitor. You can use the layout from the OBS TV on how to set this up. A few things need to be followed.

Your "RTTextureWidget" need to be named "RTTexture0". You need two "ImageWidget" one called Image and one called Background. 

> Best is to duplicate the "OBS_ScreenLayout_Smartboard.layout" and adapt it to your monitor. You can do that by adjusting the fill weight on the 4 "FrameWidget".

## Setup components
You need to add the following components to your entity:
* **OBS_PresentationDeviceComponent:** This is the main component for OBS. On this component you set the default brightness and need to link the UI layout for your monitor.
* **SCR_EditableEntityComponent:** This component is needed to change the brightness in gamemaster mode.

## Add control actions
If you wish to have the control actions for presentations directly on your device you need to add an "ActionsManagerComponent".
On the ActionsManagerComponent you need to define the following actions:
* **OBS_TurnOnOffUserAction:** Turn presentation on or off
* **OBS_NextSlideUserAction:** Go to the next slide
* **OBS_PreviousSlideUserAction:** Go to the previous slide
* **OBS_SelectPresentationUserAction:** Select the presentation that's active# Adding other your own monitors
OBS supports adding your own monitors with different 3D models.

## Create UI layout
You need to create your own UI layout for the rendertexture that's displayed on your monitor. You can use the layout from the OBS TV on how to set this up. A few things need to be followed.

Your "RTTextureWidget" need to be named "RTTexture0". You need two "ImageWidget" one called Image and one called Background. 

> Best is to duplicate the "OBS_ScreenLayout_Smartboard.layout" and adapt it to your monitor. You can do that by adjusting the fill weight on the 4 "FrameWidget".

## Setup components
You need to add the following components to your entity:
* **OBS_PresentationDeviceComponent:** This is the main component for OBS. On this component you set the default brightness and need to link the UI layout for your monitor.
* **SCR_EditableEntityComponent:** This component is needed to change the brightness in gamemaster mode.

## Add control actions
If you wish to have the control actions for presentations directly on your device you need to add an "ActionsManagerComponent".
On the ActionsManagerComponent you need to define the following actions:
* **OBS_TurnOnOffUserAction:** Turn presentation on or off
* **OBS_NextSlideUserAction:** Go to the next slide
* **OBS_PreviousSlideUserAction:** Go to the previous slide
* **OBS_SelectPresentationUserAction:** Select the presentation that's active