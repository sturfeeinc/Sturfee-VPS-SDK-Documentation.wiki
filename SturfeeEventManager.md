_class in Sturfee.Unity.XR.Core.Events_

## Description
Singleton managing the events for XR session

## Static

Method | Description
--------|----------
Instance | Gets the current instance object of `SturfeeEventManager`

## Public Events

Event | Description | Returns
------------|-------------------|---------
OnSessionReady | Fires when Sturfee XR Session is initialized and ready. |  `void`
OnSessionFailed | Fires when Sturfee XR Session initialization fails.  | `string` error 
OnLocalizationSuccessful | Fires after the localization request completes successfully. | `void`
OnLocalizationLoading | Fires when localization request is made. | `void`
OnLocalizationFail  | Fires when Localization request fails | `ErrorType` errorType, `string` error
OnDetectSurfacePointComplete | Fires after server-side raycasting finishes with a target. | `GpsPosition` gpsPosition, `Vector3` normal
OnDetectSurfacePointLoading | Fires after server-side raycasting request is made. | `void`
OnDetectSurfacePointFailed | Fires when an error occurs in the server-side raycasting process. | `void`
OnLocalizationRequestAdd | Fires when a request is captured during localization scan | `int` requestNum, `int` requestLength 
