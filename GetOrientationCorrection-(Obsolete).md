<big><pre>GetOrientationCorrection is Obsolete v1.4 onwards. Refer [GetYawOrientationCorrection](GetYawOrientationCorrection) and [GetPitchOrientationCorrection](GetPitchOrientationCorrection)</pre></big>

public Quaternion GetOrientationCorrection ()

## Description

Gets the orientation correction that can be applied to ImuProvider's orientation.

Before localization returns an Identity Quaternion.

This is the orientation that is returned from Sturfee-VPS localization service when localization call is made. 

This orientation correction(or offset orientation) which when multiplied with ImuProvider's orientation gives the orientation that can be applied to XR Camera. Refer [GetXRCameraOrientation](GetXRCameraOrientation)

#### GetOrientationCorrectionExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Constants.Enums;

public class GetLocationCorrectionExample : MonoBehaviour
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
        if(XRSessionManager.GetSession().GetOrientationCorrection() == Quaternion.Identity)
        {
            Debug.Log("GetOrientationCorrection() returns Identity before localization");
        }
        
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationSuccessful()
    {      
       Debug.Log(" Orientation correction after localization : " + XRSessionManager.GetSession().GetOrientationCorrection());                 
    }
    
}
```
