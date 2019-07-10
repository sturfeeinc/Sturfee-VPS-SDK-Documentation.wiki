_class in Sturfee.Unity.XR.Core.Session_

## Description
Current active SturfeeXR session and the most important object in the SDK. This session object is the interface between the SDK and your app.	

## Public Methods

Method | Description
------------ | -------------
[CreateSessionWithConfig](/API%20Reference/XR.Core/Session/XRSessionManager/CreateSessionWithConfig.md) | Creates an XRSession with the configuration provided using XRSessionConfig object.
[PerformLocalization](/API%20Reference/XR.Core/Session/XRSessionManager/PerformLocalization.md) | Performs localization using Sturfee VPS
[DetectSurfaceAtPoint](/API%20Reference/XR.Core/Session/XRSessionManager/DetectSurfaceAtPoint.md) | Performs a server-side raycast from any point in the screen. 
[GetSession](/API%20Reference/XR.Core/Session/XRSessionManager/GetSession.md) | Gets the current active Sturfee XR session
[GetXRCameraPosition](/API%20Reference/XR.Core/Session/XRSessionManager/GetXRCameraPosition.md) | Gets localized position in Unity scale that can be applied to XRCamera's position. If localization is not performed this will just return the position provided by ImuProvider
[GetXRCameraOrientation](/API%20Reference/XR.Core/Session/XRSessionManager/GetXRCameraOrientation.md) | Gets localized orientation that can be applied to XRCamera's rotation. If localization is not performed this will just return the orientation provided by ImuProvider
[GetXRCameraLocation](/API%20Reference/XR.Core/Session/XRSessionManager/GetXRCameraLocation.md) | Gets localized position in GPS coordinates(Lat, long, height). If localization is not performed this will just return the position provided by ImuProvider converted into GPS coordinates
[GetLocationCorrection](/API%20Reference/XR.Core/Session/XRSessionManager/GetLocationCorrection.md) | Gets corrected GPS location after localization is performed. Returns null otherwise
[GetOrientationCorrection](/API%20Reference/XR.Core/Session/XRSessionManager/GetOrientationCorrection.md) | Gets Offset orientation that can be applied to current device sensor orientation to get the correct localization. If localization is not performed this will return a Identity Quaternion.
[GpsToLocalPosition](/API%20Reference/XR.Core/Session/XRSessionManager/GpsToLocalPosition.md) | Converts GPS data into local coordinates, using Sturfee's tile system.
[LocalPositionToGps](/API%20Reference/XR.Core/Session/XRSessionManager/LocalPositionToGps.md) | Converts local coordinates to GPS lat/long, using Sturfee's tile system.
[DestroySession](/API%20Reference/XR.Core/Session/XRSessionManager/DestroySession.md) | Destroys current Sturfee XR session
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
