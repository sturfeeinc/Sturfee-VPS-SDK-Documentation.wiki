
_class in Sturfee.Unity.XR.Core.Utilities_

## Description
A helper static class that can be used to convert a Quaternion orientation between different coordinate systems. In Unity the coordinate system of the orientation returned from `Input.gyro.attitude` is based on the OS of the device. This coordinate system in Sturfee VPS SDK is referred to as `World Coordinate system`. `World Coordinate system` refers to positive X axis in East, positive Y in North and positive Z in Up direction. This coordinate system is completely different from the coordinate system that Unity uses which we call as `Unity Coordinate system` where positive X is East, positive Y is up and positive Z is North. 

For the sake of consistency it is required by this SDK to convert all the orientation into one unique coordinate system which is `Unity coordinate system` 

## Public Methods

Method | Description
------------ | -------------
UnityToWorld | Converts Unity Coordinates into World Coordinates
WorldToUnity | Converts World Coordinates into Unity Coordinates
