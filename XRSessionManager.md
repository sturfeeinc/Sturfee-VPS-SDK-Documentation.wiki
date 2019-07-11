_class in Sturfee.Unity.XR.Core.Session_

## Description
Current active SturfeeXR session and the most important object in the SDK. This session object is the interface between the SDK and your app.	

## Public Methods

Method | Description
------------ | -------------
[CreateSessionWithConfig](CreateSessionWithConfig) | Creates an XRSession with the configuration provided using XRSessionConfig object.
[PerformLocalization](PerformLocalization) | Performs localization using Sturfee VPS
[DetectSurfaceAtPoint](DetectSurfaceAtPoint) | Performs a server-side raycast from any point in the screen. 
[GetSession](GetSession) | Gets the current active Sturfee XR session
[GetXRCameraPosition](GetXRCameraPosition) | Gets localized position in Unity scale that can be applied to XRCamera's position. If localization is not performed this will just return the position provided by ImuProvider
[GetXRCameraOrientation](GetXRCameraOrientation) | Gets localized orientation that can be applied to XRCamera's rotation. If localization is not performed this will just return the orientation provided by ImuProvider
[GetXRCameraLocation](GetXRCameraLocation) | Gets localized position in GPS coordinates(Lat, long, height). If localization is not performed this will just return the position provided by ImuProvider converted into GPS coordinates
[GetLocationCorrection](GetLocationCorrection) | Gets corrected GPS location after localization is performed. Returns null otherwise
[GetOrientationCorrection](GetOrientationCorrection) | Gets Offset orientation that can be applied to current device sensor orientation to get the correct localization. If localization is not performed this will return a Identity Quaternion.
[GpsToLocalPosition](GpsToLocalPosition) | Converts GPS data into local coordinates, using Sturfee's tile system.
[LocalPositionToGps](LocalPositionToGps) | Converts local coordinates to GPS lat/long, using Sturfee's tile system.
[DestroySession](DestroySession) | Destroys current Sturfee XR session
StopScan  | Stops and rests multiframe scan during localization
ForceLocaltionUpdate  | Forces Session to update the user's location from the passed in GPS location (by default this will use IGpsProvider)
ForcePositionUpdate | Forces Session to use the position parameter for the XR Camera


## Properties

Property Name | Description
--------------- | ------------
ImuProvider | Returns the ImuProvider interface the current XR session is configured with.
GpsProvider | Returns the GpsProvider interface the current XR session is configured with.
VideoProvider | Returns the VideoProvider interface the current XR session is configured with.

## Outputs
N/A

## Example
N/A
