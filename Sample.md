

_Scene in Sturfee/Examples/Sample_

This scene is a representation of how an actual testing would look like without having to make a build on a device. Notice the ProviderSet in SturfeeXRSession inspector is set to `Custom/Sample Provider Set`.

Note : This scene is useful in understanding the localization process. It removes the dependency on using device's sensors for IMU and GPS data and also the camera. 

__Sample Provider set__ is the provider set that provides with the providers that are used to simulate a real test field.

  `SampleVideoProvider` : Simulates device's back camera by displaying a set of frames stored in an array.
  `SampleImuProvider` : Provides IMU orientation to XRCamera by reading orientation from data stored in a text file. This file consists of orientation mapped for each frame that is used by SampleVideoProvider
  `DebugGpsProvider` : Allows to set GPS values in inspector which will be provided to XRSession

  `SampleManager` : Keeps frame array and the data(text) file. Also does the mapping between frames and their respective orientation in Data(text) file.



### GameObjects :

  __SturfeeXrSession__ : Initializes XRSession using the the selected provider set in ProviderSet dropdown.   
 
  __LocalizationManager__ : Handles all aspects of localization, including the UI, calls to the Sturfee VPS server, and event handling.  

  __SturfeeUIManager__ : Provides helpful UI functionality outside of localization.  

  __SturfeeXRCamera__ : Applies Pose obtained from XRSession to XRCamera. XRCamera GameObject should have the tag `XRCamera`   

  __SturfeeXRLight__ : A GameObject with Light component which gets its intensity and color values based on sun's direction at the location provided by GPS Provider.   

  __LookUpTrigger__ : Requires the user to orient their phone camera upwards before localizing.  
 
  __HelloVPS__ : Example script that demonstrates how to use Sturfee-VPS API calls after localization is complete. Also includes calls to perform Relocalization


