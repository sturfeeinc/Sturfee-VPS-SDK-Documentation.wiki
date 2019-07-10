A provider set is a combination of an ImuProvider, a GpsProvider and a VideoProvider. This SDK provides with pre-defined provider sets that are designed to work with different platforms supported by this SDK. For example, ArCore has ArCoreImuProvider to get orientation reading from ArCore plugin whereas ArKit has ArKitImuProvider to read orientation reading from ArKit plugin and same goes for VideoProvider. By selecting Android/ArCore Provider Set in inspector of SturfeeXRSession gameobject, all the providers needed for Arcore would be updated in inspector. Similarly, if changed to IOS/Arkit Provider set, all providers will again be changed and set based on ArKit.



All providers updated/changed in inspector will then be used to configure XRSession.
