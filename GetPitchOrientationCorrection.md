public Quaternion GetPitchOrientationCorrection ()

## Description

Gets the Pitch orientation correction that can be applied to ImuProvider's orientation.

Before localization returns an Identity Quaternion.

This is the orientation that is returned from Sturfee-VPS localization service when localization call is made. 

This orientation correction(or offset orientation) which when post-multiplied with ImuProvider's orientation gives the partial orientation that can be applied to XR Camera. Other partial orientation is provided by [GetYawOrientationCorrection](GetYawOrientationCorrection)

Refer [GetXRCameraOrientation](GetXRCameraOrientation)

#### GetPitchOrientationCorrectionExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Constants.Enums;

public class GetPitchOrientationCorrectionExample : MonoBehaviour
{  
    private void Awake()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
        SturfeeEventManager.Instance.OnLocalizationSuccessful += OnLocalizationSuccessful;        
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady -= OnSessionReady;
        SturfeeEventManager.Instance.OnLocalizationSuccessful -= OnLocalizationSuccessful;        
    }
    private void OnSessionReady()
    {
        if(XRSessionManager.GetSession().GetPitchOrientationCorrection() == Quaternion.Identity)
        {
            Debug.Log("GetPitchOrientationCorrection() returns Identity before localization");
        }
        
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationSuccessful()
    {      
       Debug.Log("Pitch Orientation correction after localization : " + XRSessionManager.GetSession().GetPitchOrientationCorrection());                 
    }
    
}
```