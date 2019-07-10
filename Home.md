# About the SDK
### Localization and Geometry Detection
GPS is used in all modern location-based applications to detect the position of the user in the world. However, GPS measurements (latitude, longitude, altitude) are insufficient for Augmented Reality applications. Overlaying the real world with digital data needs more than just GPS – it needs __Visual Positioning Service__ or VPS.
Sturfee has developed the world’s first city-scale VPS using cutting edge advancements in satellite imaging, deep learning, geometrical computer vision, and big data to provide on-the-ground localization and environmental awareness to cameras based on what’s seen from the sky.
Using just a few pictures from your camera device, we are able to determine:


    1. accurate user location
    2. user’s orientation and gaze target
    3. 3D geometry of the local surroundings (planar surfaces and meshes)

### VPS Localization Flow

VPS localization follows roughly the same flow for each app using the Sturfee-VPS SDK.
1. Initialize the XR Session using the [XRSessionManager](/API%20Reference/XR.Core/Session/XRSessionManager.md) (Turns on the device camera and starts the GPS)
2. Point the camera at the surroundings (take image(s))
3. Ask the SDK to localize (send image(s) to the server)
4. Wait for the localization to complete (server response; usually within 3-7 seconds)
5. Initiate the AR experience (use your imagination!)



# Requirements

In order to use VPS, we have several hardware and software requirements.

#### Outdoors ONLY

Sturfee VPS technology only works on the streets! So go outside and experience world-scale AR at its finest.

#### GPS Accuracy: 30m

We use GPS coordinates as a proxy for your rough position and then fine tune that with VPS. As such, VPS won’t work correctly if your GPS is off by more than 30 meters. 


#### Unity: version 2018.2.10f1

While the Sturfee-VPS SDK can work on older versions of Unity, we are officially supporting Unity 2018.2.10f1. This is especially important for integrating with ARkit and ArCore.

    
# Setup 
We encourage you to go through the [Getting Started](/Quickstart/Getting%20Started.md) document.

1. Save Sturfee-VPS-SDK_v1.3 (provided only by Sturfee) in your local file system.
2. Keep the token (provided only by sturfee) handy for next step.
3. Import the package from step 1 into Unity (Double-click the package or drag-drop in Unity)
4. `Sturfee -> Configure` window and paste the token from step 2 in API key (under Subscription tab) and hit "Request Access"    

# Testing

    1. Depending on the platform select appropriate scene from Assets/Sturfee/Examples/
    2. Make a build and step out on the streets and open the app
    3. To begin with anything with this SDK you need to localize. Press Align/scan(Capture button) to localize yourself.
    4. Once localization is complete, you can touch on any buildings/terrain that you can see and a grid will appear along with the direction in which the building/terrain is facing.

