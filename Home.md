This document has some detailed information about the EasyFingerCamera.

EasyFingerCamera is the camera control system in mobile games. (Also, available on PC platforms)


# Introduction
This is the camera control system scripts. There are two features in this asset.

## Zoom system
- Using a mouse wheel on a PC platform.
- Using two fingers pinch system on a mobile platform.

## Movement system
- Using a mouse button on a PC platform.
- Using a finger drag system on a mobile platform.

Each feature contains smooth interpolations. Of course, it supports tough methods. You can select which one use.

In the demo scene, there is a runtime inspector UI on the game view. You can control the variables on a mobile device at runtime without additional build.


# Project structure
![scene_path](https://user-images.githubusercontent.com/438767/93008141-62439e00-f5ac-11ea-963a-80e2ecfd0de8.png)

Open the _demo_ scene file in the above path.


![scene_hierarchy](https://user-images.githubusercontent.com/438767/93008140-61ab0780-f5ac-11ea-9e9f-001593f731dc.png)

You can see _EFCPivot_ game object in the hierarchy.


The _EFCPivot_ game object is the main object of this system. It contains main feature scripts. The _MainCamera_ object is the child of this object.

![camera_structure](https://user-images.githubusercontent.com/438767/93008133-57890900-f5ac-11ea-85cb-76c464bfe5ec.png)

When you try to drag your mouse button(or touch on a mobile platform), the transform of _EFCPivot_ would move instead of the _MainCamera_ object directly.
This is very useful in third-person camera systems.


![efc_main_scripts](https://user-images.githubusercontent.com/438767/93008137-6079da80-f5ac-11ea-9b6f-c3528a11c066.png)

There are three main scripts on this system.

Let's hop into each feature.


# Translate
![efc_translate_hierarchy](https://user-images.githubusercontent.com/438767/93008138-61127100-f5ac-11ea-8330-e9c8cbf8ff58.png)

Click the _EFCPivot_ game object. You can see the two scripts. The first one is _EFCTranslate_ component. This implements the movement of the camera.
In the inspector, there are some variables you can edit.
> **Invert direction** : Reverse the direction of movement. For example, When you drag your mouse to left, the camera would move in the same direction.

> **Sensitivity** : This variable is the touch sensitivity to start features. If this variable is bigger, you should move your finger very long before move the camera. If this variable is smaller, the camera would move directly after you had touched. This is useful for mobile devices.

> **Move speed** : The speed of movement.

> **IsApplyZoomRate** : Depending on current zoom status. With maximum zoom, the movement becomes rapid and can be adjusted smoothly.

> **IsSmooth** : Smooth movement of tough movement.

> **Acceleration** : Acceleration of the movement. If this variable is smaller, the camera slides. If this variable is bigger, it moves instantly.

> **IsIgnoreOnUI** : Ignore touch detection on a UI element.

> **Touch correction** : Used on a touch correction on a mobile platform.

> **Selected button** : Used on a PC platform the select which button to use.


# Zoom
![efc_zoom_hierarchy](https://user-images.githubusercontent.com/438767/93008139-61ab0780-f5ac-11ea-867a-7596b2bac5dd.png)

> **Target Camera** : The target camera to zoom.

> **Hidden Zoom Target** : A hidden transform object for the zoom system. If you select the zoom type is _Position_, this would be used to move the _TargetCamera_ object.

> **IsSmooth** : Smooth zoom.

> **Zoom Speed** : The speed of the zoom in perspective mode.

> **Orth Zoom Speed** : The speed of the zoom in orthographic mode.

> **Zoom Type** : You can choose between _Fov_ and _Position_.

> **Min Fov** : Minimum field of view on perspective mode.

> **Max Fov** : Maximum field of view on perspective mode.

> **Min Distance** : Minimum distance of view on perspective mode.

> **Max Distance** : Maximum field of view on perspective mode.

> **Min Ortho Size** : Minimum camera size of view on orthographic mode.

> **Max Ortho Size** : Maximum camera size of view on orthographic mode.



# Build
