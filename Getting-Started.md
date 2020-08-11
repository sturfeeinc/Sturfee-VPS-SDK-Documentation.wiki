# Getting Started

## Prerequisites

- Unity 2019.3.15f1
- Unity Android Module (**even if you are not building to Android**)
- Unity iOS Module (**even if you are not building to iOS**)

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Unity+2.0/Modules.png "Android and iOS Modules")

## Unity SDK Setup

1. If it is the first time you are using this SDK then you can skip this step and start from step 2.

            Before installing the package : 
         
            1. Delete folder GoogleARCore
            2. Delete folder Sturfee
            3. Delete folder UnityArKitPlugin
            4. Remove layers `sturfeeBuillding`, `sturfeeTerrain` and `sturfeeBackground` by selecting "Edit Layers" from `Layers` tab located top-right in Unity Editor

            After Installing the package (after step 3 below)

            1. If you have a scene outside Assets/Sturfee folder and that scene has `SturfeeXrSession` prefab, then delete that GameObject(don't delete prefab) and add it again from Sturfee-->Configure window by going to objects tab and selecting `Create SturfeeXRSession`
            2. Go to Player Settings --> Other Settings and update `Scripting Runtime Version` from  .NET 3.5 to .NET 4.x


2. Download `Sturfee-VPS-SDK_v1.4.5x.unitypackage` provided by Sturfee
3. In Unity, go to `Assets->Import Package->Custom Package...` and navigate to the file you downloaded in step 2
4. After the package is imported, go to Sturfee->Configure in the main menu

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_sturfee-menu-1.JPG "Sturfee Menu")
   
5. Open Package Manager window and add `Multiplayer HLAPI` and `XR Legacy Input Helpers` packages

6. Paste your access token that was provided by Sturfee and hit "Request Access"

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_request-access-1.JPG "Request Access")
   
7. This should unlock more options in the Sturfee Editor window. Keep this window open for the next section.

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_access-success-1.JPG "Access Granted")
   

## AR Scene Setup

1. Delete the default "Main Camera" from the scene
2. In the Sturfee Editor window, click on the "Objects" tab

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_objects-tab-1.JPG "XR Objects")
   
3. If this is your first time, you should see "First time Setup". Go ahead and click that before proceeding further.
4. Click the "Create XRSession" button and note that a new GameObject was added to the scene
5. Click the "Create XRCamera" button and note that a new Camera was added to the scene
6. Click the "Create WorldAnchor" button and note that a new GameObject was added to the scene 
7. In the scene, add a 3D object (i.e. Cube, Sphere, etc) as a child to the new WorldAnchor GameObject

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_scene-setup-1.JPG "Scene Setup")
   
8. Click on the WorldAnchor in the hierarchy and find the attached WorldAnchor script in the inspector. Set the GPS coordinates somewhere nearby (you can use an online map to get a valid location and elevation, such as [this](http://www.mapcoordinates.net/en)).

   ![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_map-for-world-anchor-setup-1.JPG "Map for World Anchor")
   
9. Add LocalizationManager prefab from Assets/Sturfee/SDK/Localization to your scene. This will take care of all aspects of localization, including the UI, calls to the sturfee VPS server, and event handling.
10. Finally add SturfeeUIManager prefab from Assets/Sturfee/Resources/UI/SturfeeUI which provides helpful UI functionality outside of localization


   
## ARkit and ArCore

### Change Provider Set

ArCore                     |  ArKit
:-------------------------:|:-------------------------:
![](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Images/GettingStarted/unity-sdk-arcore-provider.png)  |  ![](https://sturfee-public-share.s3-us-west-1.amazonaws.com/Documentation/Images/GettingStarted/unity-sdk-arkit-provider.png)

### Setting up ArKit *
  
1. Find the `SturfeeXRSession` object in the scene and in the Provider Set dropdown in Inspector select IOS/ArKit Provider Set.
2. Add LocalizationManager prefab from Assets/Sturfee/SDK/Localization to your scene. This will take care of all aspects of localization, including the UI, calls to the sturfee VPS server, and event handling.
3. Add SturfeeUIManager prefab from Assets/Sturfee/Resources/UI/SturfeeUI which provides helpful UI functionality outside of localization
 
### Setting up ArCore
 
1. Go to `Edit->Project Settings->Player Settings` to open the Player Setting inspector window
2. Scroll down to `XR Settings` section and check `ArCore Supported`. Remember to uncheck if not working with ArCore
3. Find the `SturfeeXRSession` object in the scene and in the `Provider Set` dropdown in Inspector window, select `Android/ArCore Provider Set`.
5. Add LocalizationManager prefab from Assets/Sturfee/SDK/Localization to your scene. This will take care of all aspects of localization, including the UI, calls to the sturfee VPS server, and event handling.
6. Add SturfeeUIManager prefab from Assets/Sturfee/Resources/UI/SturfeeUI which provides helpful UI functionality outside of localization

## Build

### Android

1. Go to File->Build Settings and change your platform to Android
2. Click the "Player Settings" button
3. Find the "Other Settings" in the Editor window and edit the **Package Name** to your choice
4. Save and Build the Project

### iOS *

1. Go to File->Build Settings and change your platform to iOS
2. Click the "Player Settings" button
3. Find the "Other Settings" in the Editor window and set the **Bundle Identifier** to your choice
4. Make sure Camera and Location permissions are enabled (Player Settings -> iOS tab -> Other Settings -> Configuration section)

![alt text](https://s3-us-west-1.amazonaws.com/sturfee-public-share/Documentation/Images/GettingStarted/unity-sdk_arkit-permissions-1.JPG "ARkit permissions")

5. Save and Build the Project

## Play

After you deployed the build onto your device, go outside near the location where you added your `WorldAnchor` object and start the app (make sure you're in landscape orientation). Once the device camera feed starts, point your camera outward and hit the scan button and follow the arrows on screen to capture images. After few seconds, you should see your object exactly where you placed it on the map!


## Next Steps

1. Now that you've set up the SDK, go check out the [Overview](Home) to understand more about how our technology works so you can start building your own Sturfee VPS app.
2. Also checkout the API reference for XRSession [here](XRSessionManager)

