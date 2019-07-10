
_class in Sturfee.Unity.XR.Core.Utilities.Extensions_

## Description
A static extension classs that adds extension to location based models like `UtmPosition` and `GpsPosition`

## Public Methods

Method | Used on  | Description 
------------ | ------------- | ---------
ToVector3 | `UtmPosition` | Returns a new `Vector3` in World coordinate system(x : East +ve, Y : North +ve and Z: Up +ve)
ToUnityVector3 | `UtmPosition` | Returns a new `Vector3` in Unity coordinate system(x : East +ve, Y : Up +ve and Z: North +ve)
ToFormattedString | `UtmPosition` | Returns readable string format of a `UtmPosition` object
ToFormattedString | `GpsPosition` | Returns readable string format of a `GpsPosition` object

