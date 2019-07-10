
An XRSession is a session during which all the XR services offered by Sturfee-VPS-SDK can be performed. 

A session can be initialized by configuring 3 different types of providers(`ImuProvider`, `GpsProvider`, and `VideoProvider`) configured via provider set. Refer [Providers](Customize/Providers/Providers.md) page on how to configure providers.

Once session is ready, an event `OnSessionReady` is called after which all XR related API calls are available to call. 
Some important XR functions to consider :

### PerformLocalization():
  Aligns physical camera(device camera) with digital camera(unity camera). Since device sensors has errors in GPS and IMU readings, performing localization will correct these errors and overlay digital data correctly on top of actual physical world. This alignment is based on the image(s) captured from the device, so it is important to that we point towards structures(buildings) while making `PerformLocalization` call, or in other words, during Scan.

### DetectSurfaceAtPoint(): 
  Performs a raycast from the provided input position and returns with a GPS position and a normal vector of the structure where the raycast has hit. This function cannot be performed before the `PerformLocalization()` request is complete. This is because without localization, the device's IMU and GPS sensors will have errors in their accuracy and the raycast will not hit on the structure that you see on your device.


