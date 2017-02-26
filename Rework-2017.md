# Rework 2017
I'm reworking the core rendering pipeline for Motion to eliminate some of the complexity and to bring better control to the application. The new branch is "rework2017" and offers the following (mostly boring) new features:

## General Features
 - Motion now renders via Processing 3!
 - The core context is now separate from each scene
 - Motion now offers "Scenes" instead of "Layers". Each scene has a context passed to it of type P3D or P2D
 - There is now a debug context (available to each scene)
 - There is now an overlay context (available to the application and separate from the scene) | This will allow Spout and Syphon broadcast with or without the overlays to make editing easier.
 - Brushes have been reworked and are now "Vector by Default" meaning they try to fill large gaps
 - Vector rendering and calculation is now in the main draw loop rather than at the Brush level (eliminating a lot of complexity)
 - The event rendering now happens during the main `update` method rather than the adhoc method in the first version. This should allow for more consistent playback of the simulations.
 - Scenes are reset by default now allowing a simple "Reload" to reset all the variables

## Boring Features
 - KeyMapping is now based on a `HashMap<char, method>` scheme so that it will be easy to add keymaps
 - KeyMapping can be overriden by an individual scene as needed

## Library Updates
 - PixelFlow is included in the project by default
 - controlp5 is likely on the way

As always, if you have a question or want to use a feature please let me know.