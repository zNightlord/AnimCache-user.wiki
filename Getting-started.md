# Getting started
To get started, download the addon from Gumroad, Kofi or Blender Market then you have an archive zip file to install.

## Install the addon
Open Blender go to Edit > User Preferences. \
Go to the addon panel and press install addon button. \
A file explorer pops up depends on your operator system, naviagte to where you placed the zip file and install it.

## General Interface
![image](https://github.com/zNightlord/AnimCache-user/assets/61040487/391dbe26-0da2-4245-9220-d77541ced9c0) \
*This is the interface of the addon*

## How to use
The addon is relatively simple, first you need to tell it what armature rig should use to cache.

### Initialize your armature, rig
- In the 3D Viewport, open the N-panel, go to Animation, you can see the AnimCache panel  
- If you aren't select an armature object, select one. "Initialize" button will display, press it.

### Create a cache shot
- After you initialize the rig you should able to see more things show up
- Under the Cache shots, press the `+` button to create a shot

### Cache and remove cache
- You have a shot created, select one, the number properties next to its name is start and end frame. 
- Change that to your frame range you need to cache.
- Under there is a Cache button, press it to cache, next to it for removing the cache press the *trash can icon* 🗑️ button.
### Preview the cache
On top there are preview mode buttons:
- Cache: please select this to preview the cached shot
- Proxy: preview the proxy objects for performance.
- Deform: original rig mesh, default.

## Others buttons(Advanced)
Advanced Dropdown: \
![image](https://github.com/zNightlord/AnimCache-user/assets/61040487/7d2f47b2-168c-4b12-b025-80bb5181474a) \
Auto Update: enable shot change, rig hide update on frame scrubbing/ \
Toggle GeoObject/ Armature: Switching between the current armature and the geometry node object. \
Mesh and proxy collections: collections for storing the objects for the addon to use. \


Fit frame range: \
![image](https://github.com/zNightlord/AnimCache-user/assets/61040487/bd88956c-7546-4fcc-b9af-e37908f58790)
- Scene: take your current scene start and end to your active cache shot. \
- Shot: take your active Blender shot start and end to your active cache shot. \

# Extras
## Advanced Settings
- Toggle between the armature and geometry nodes object that cache for debugging
- Collections and Geometry Node Object
- Update frame changes checkbox

## Planned Features
- Split to Proxy objects
- Others caching workflows
