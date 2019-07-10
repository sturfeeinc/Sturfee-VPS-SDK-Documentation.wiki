

public Vector3 GetXRCameraLocation ()

## Description

Gets position in GPS coordinate system. This position can be set on to XRCamera after converting it into Unity Local space

Before any localization is performed, GetXRCameraLocation() returns the position provided by GpsProvider's GPS position. After localization is performed/complete, GetXRCameraLocation() will return the vps-corrected GPS position.

__Note__ : If a session is initialized with ArKit/Arcore, GetXRCameraLocation() will add the relative position received from ArKit/ArCore tracking

For Example : 
  Lets say my device is at GPS: 37.12345, -121.12345 which when converted to unity local space returns (35, 86) and after localization the corrected GPS is 37.12456, -121.12456 which in unity local space is (41, 81)
  
  At any point if I move 5 meters to right and 10 meters forward, i.e., I move by a relative position of(5, 10) then
   1. __Without ArKit/ArCore__ : Without ArKit/ArCore phone cannot determine this relative position so the position returned by GetXRCameraLocation() will always be (37.12345, -121.12345) before localization and (37.12456, -121.12456) after localization.
   2. __With ArKit/ArCore__ : With ArKit/ArCore phone can track the relative position so the position returned by GetXRCameraLocation() will  be [(35, 86) + (5, 10) = (40, 96)] => converted to GPS scale before localization and [(41, 81) + (5,10) = (46, 91)]=> converted to GPS scale after localization

#### GetXRCameraLocationExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Constants.Enums;

public class GetXRCameraLocationExample : MonoBehaviour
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
        Debug.Log(" XR camera's location before localization : \n" +
        "Latitude : "  + XRSessionManager.GetSession().GetXRCameraLocation().Latitude + " \n" +
        "Longitude : "  + XRSessionManager.GetSession().GetXRCameraLocation(.Longitude + " \n" +
        "Height : "  + XRSessionManager.GetSession().GetXRCameraLocation().Height;
        
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationComplete(AlignmentStatus status)
    {
        if(status == AlignmentStatus.Done)
        {
            Debug.Log(" XR camera's vps-corrected location after localization : \n" +
            "Latitude : "  + XRSessionManager.GetSession().GetXRCameraLocation().Latitude + " \n" +
            "Longitude : "  + XRSessionManager.GetSession().GetXRCameraLocation().Longitude + " \n" +
            "Height : "  + XRSessionManager.GetSession().GetXRCameraLocation().Height;
        }
    }
    
}
```
