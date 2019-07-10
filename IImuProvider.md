_interface in Sturfee.Unity.XR.Core.Providers.Interfaces and implements interface `IProviderState`_

## Description
Interface that needs to be followed while creating a IMU Provider

## Public Methods

Method | Description | Returns 
------------ | ------------- | ----------
GetOrientation | Gets the world orientation of device in unity space* | `Quaternion`
GetOffsetPosition | Gets the relative position in world space ** | `Vector3`

`*` World orientation implies the orientation in respect to true north heading such that the forward Z-axis(north axis) at 45˚ is pointing North-east. Unity space implies orientation should be Unity Coordinates and not World coordinates  
([OrientationUtils](/documentation/API%20Reference/XR.Core/Utilities/OrintationUtils.html ) )

`**` World Space implies position with respect to true north heading and not the start position
