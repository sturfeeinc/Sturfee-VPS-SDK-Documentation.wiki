

_Scene in Sturfee/Examples/Android_

This scene represents how XRSession can be initialized for any Android device. Notice the ProviderSet in SturfeeXRSession inspector is set to `Android/Sensor Provider Set`. This Provider set reads orientation values and renders back camera rendering using raw values recieved from phone's sensor like IMU and back camera instead of relying on tracking plugins like ArKit/ArCore. 

### GameObjects :

  __SturfeeXrSession__ : Initializes XRSession using the the selected provider set in ProviderSet dropdown.   
 
  __LocalizationManager__ : Handles all aspects of localization, including the UI, calls to the Sturfee VPS server, and event handling.  

  __SturfeeUIManager__ : Provides helpful UI functionality outside of localization.  

  __SturfeeXRCamera__ : Applies Pose obtained from XRSession to XRCamera. XRCamera GameObject should have the tag `XRCamera`   

  __SturfeeXRLight__ : A GameObject with Light component which gets its intensity and color values based on sun's direction at the location provided by GPS Provider.   

  __LookUpTrigger__ : Requires the user to orient their phone camera upwards before localizing.  
 
  __HelloVPS__ : Example script that demonstrates how to use Sturfee-VPS API calls after localization is complete. Also includes calls to perform Relocalization

