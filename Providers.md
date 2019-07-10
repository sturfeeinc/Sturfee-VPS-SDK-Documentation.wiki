# Providers
Providers drive the way the XRSession is initialized. They play one of the most important role throughout the session lifecycle. As of now, we need 3 providers as described below to create a session :

### ImuProvider 
   Provides your device's orientation and position to the SDK. In most cases it would be the gyroscope reading from the device sensors for orientation. If you are using AR plugins like ArKit and ArCore you can use the orientation and position provided by these plugins.

### GpsProvider
   Provides current GPS position of your device.  
    
### VideoProvider
   Provides background video that keeps running throught the session. Since this is AR, it is highly likely that it'll be the Webcam rendering from the back camera of your phone/device.

