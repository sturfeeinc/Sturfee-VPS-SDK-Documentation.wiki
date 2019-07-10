

public void PerformLocalization()

## Description

Performs the localization using Sturfee VPS. [Localization](/Overview/What%20is%20Localization.md) implies correcting the position and orientation of XRCamera. If session is not localized, this function will require to capture multiple frames. After successful localization, it will only require one single frame to capture.


### Events
Event Name |   Description
----------|---------
OnLocalizationLoading | Event called when localization request is made to VPS Service
OnLocalizationSuccessful | Event called when localization request is complete. Also returns with a raycast hit target from the center of screen, if not on Tier 3.
OnLocalizationRequestAdd | Fires when a request is captured during localization scan. 
OnLocalizationFail  | Fires when Localization request failed

#### Localize.cs

```
using Sturfee.Unity.XR.Core.Session;

public class Localize : MonoBehaviour
{  
    //Single frame
    public void OnLocalizeButtonPress()
    {  
        SetupGazeTargets(ScanProperties.TargetCount);   // TargetCount => numOfFrames to capture
    }
    
    private void SetupGazeTargets(int numOfFrames)
    {
        //Setup gaze target for numOfFrames 
        
        //pseudocode
        foreach(gazetargets)
        {
            //This is called "numOfFrames" times
            XRSessionManager.GetSession().PerformLocalization();    
        }
    }
}

```

#### LocalizationHandler.cs

```
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Constants.Enums;

public class LocalizationHandler : MonoBehaviour
{  
    private void Awake()
    {                        
      SturfeeEventManager.Instance.OnLocalizationSuccessful += OnLocalizationSuccessful;
      SturfeeEventManager.Instance.OnLocalizationLoading += OnLocalizationLoading;
      SturfeeEventManager.Instance.OnLocalizationRequestAdd += OnLocalizationRequestAdd;
      SturfeeEventManager.Instance.OnLocalizationFail += OnLocalizationFail;
    }

    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnLocalizationSuccessful -= OnLocalizationSuccessful;
        SturfeeEventManager.Instance.OnLocalizationLoading -= OnLocalizationLoading;
        SturfeeEventManager.Instance.OnLocalizationRequestAdd -= OnLocalizationRequestAdd;
        SturfeeEventManager.Instance.OnLocalizationFail -= OnLocalizationFail;
    }
    
    public void OnLocalizationRequestAdd(int requestNum, int requestLength)
    {
        Debug.Log( "Request num " + requestNum + " out of " + requestLength + " added for scan " );
    }
    
    private void OnLocalizationLoading()
    {
        Debug.Log("Localization in progress...");    
    }

    private void OnLocalizationSuccessful ()
    {
        Debug.Log ("Localization Successful. XRCamera's position and rotation updated/corrected");    
    }
  
  private void OnLocalizationFail(ErrorType errorType, string error)
  {
        if(error == ErrorMessages.Localization.PitchError)
        {
            errorToDisplay = "Please look forward while scanning";
        }
        else if (error == ErrorMessages.Localization.RollError)
        {
            errorToDisplay = "Please do not tilt your phone while scannning";
        }
        else if (error == ErrorMessages.Localization.YawError)
        {
            errorToDisplay = "IMU Error";
        }
        else if (error == ErrorMessages.Localization.UserMovedError)
        {
            errorToDisplay = "Moving is not allowed while scanning. Please stand still while all the frames are scanned";
        }
        else if (error == ErrorMessages.Localization.ScoreError)
        {
            errorToDisplay = "Insufficient features for localization.";
        }
        else if (error == ErrorMessages.Localization.RelocalizationDistanceError)
        {
            errorToDisplay = "Relocalization can only be performed when distance covered from last successful localization is more than 15";
        }  
  }
}
```
