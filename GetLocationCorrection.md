

public GpsPosition GetLocationCorrection ()

## Description

Gets the location correction after localization is performed. 

Before localization it returns null.

This is the exact same GPS position that is returned from Sturfee-VPS localization service when localization call is made. 

GetLocationCorrection() does not add any relative position(or [ImuProvider's](IImuProvider) Offset position). To get the location with relative position added use [GetXRCameraLocation](GetXRCameraLocation)

#### GetLocationCorrectionExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Constants.Enums;

public class GetLocationCorrectionExample : MonoBehaviour
{  
    private void Awake()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
        SturfeeEventManager.Instance.OnLocalizationComplete += OnLocalizationComplete;        
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
        SturfeeEventManager.Instance.OnLocalizationComplete += OnLocalizationComplete;        
    }
    private void OnSessionReady()
    {
        if(XRSessionManager.GetSession().GetLocationCorrection() == null)
        {
            Debug.Log("GetLocationCorrection returns null before localization");
        }
        
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationComplete(AlignmentStatus status)
    {
        if(status == AlignmentStatus.Done)
        {
            Debug.Log("XR camera's vps-corrected location after localization : \n" +
            "Latitude : "  + XRSessionManager.GetSession().GetLocationCorrection().Latitude + " \n" +
            "Longitude : "  + XRSessionManager.GetSession().GetLocationCorrection().Longitude + " \n" +
            "Height : "  + XRSessionManager.GetSession().GetLocationCorrection().Height;
        }
    }
    
}
```
