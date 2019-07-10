_interface in Sturfee.Unity.XR.Core.Providers.Interfaces and implements interface `IProviderState`_

## Description
Interface that needs to be followed while creating a Video Provider

## Public Methods

Method | Description | Returns 
------------ | ------------- | ----------
GetCurrentFrame | Gets current frame of video as an image | `Texture2D`
GetHeight | Gets height of the video texture | `int`
GetWidth | Gets width of the video texture | `int`
IsPortrait | Determines whether the screen orientation is portrait | `bool`
GetProjectionMatrix | Gets Projection Matrix of Device Camera | `Matrix4x4`
GetFOV  | Gets Field of View of Device Camera | `float`
