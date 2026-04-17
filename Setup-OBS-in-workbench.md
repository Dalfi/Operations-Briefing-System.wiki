# Prefabs
* **OBS_Controller.et:** If you wish to have a control panel that is not on the TV you can use this prefab.
* **OBS_TV_01.et:** Prefab of the TV.

# Presentation Configs
Presentations are organized in a config file.
Each Presentation consists of a name and a list of images for the presentation.
> Images get scaled to fit the display area, if you wish to avoid stretching your texture should be in the aspect ratio 16:9.

> Your images should be named with the suffix "_UI" this ensures the correct import settings.

## Global Config
If you wish to define presentations global for your mod then all you have to do is create an overwrite of the config file "Configs/Presentations/OBS_PresentationsConfigList.conf".

## Mission Config
If you want to define presentations on a mission basis then you need to create your own config files of the type "OBS_PresentationConfig_List". 
Then you need to set the "Presentations List" attribute on your game mode entity.
