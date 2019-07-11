

public Vector3 GetXRCameraLocation ()

## Description

Gets position in `SPS`, i.e.,Spatial Coordinate System(Lat, long). This position cannot be directly set on XRCamera's transform.position since unity doesn't work with lat, long. To set this position on XRCamera, we can either convert this position to Unity Coordinate System(`UCS`) by using [`GpsToLocalPosition`](GpsToLocalPosition) or can can call [`GetXRCameraPosition`](GetXRCameraPosition) which is equivalent to GetXRCameraLocation but returns position in `UCS`

Before any localization is performed, GetXRCameraLocation() returns position provided by GpsProvider's GPS position. After localization is performed/complete, GetXRCameraLocation() will return VPS-corrected GPS position.

__Note__ : If a session is initialized with ArKit/Arcore, GetXRCameraLocation() will add the relative position received from ArKit/ArCore tracking

### For Example : 

  Let's say our device is at GPS: 37.12345, -121.12345 whose equivalent `UCS` position is (35, 86). 

After localization, we get corrected GPS from SDK which is , let's say 37.12456, -121.12456, which when  converted into `UCS` becomes (41, 81)
  
  At any point if we move 5 meters to right and 10 meters forward, i.e., we move by a relative position of(5, 10) then
   1. __Without ArKit/ArCore__ : Without ArKit/ArCore phone cannot determine this relative position so the position returned by GetXRCameraLocation() will always be (37.12345, -121.12345) before localization and (37.12456, -121.12456) after localization.
   2. __With ArKit/ArCore__ : With ArKit/ArCore phone can track the relative position so the position returned by GetXRCameraLocation() will  be [(35, 86) + (5, 10) = (40, 96)] => converted to `SPS` before localization and [(41, 81) + (5,10) = (46, 91)]=> converted to `SPS` after localization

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
        SturfeeEventManager.Instance.OnLocalizationSuccessful += OnLocalizationSuccessful;        
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
        SturfeeEventManager.Instance.OnLocalizationSuccessful += OnLocalizationSuccessful;        
    }
    private void OnSessionReady()
    {
        Debug.Log(" XR camera's location before localization : \n" +
        "Latitude : "  + XRSessionManager.GetSession().GetXRCameraLocation().Latitude + " \n" +
        "Longitude : "  + XRSessionManager.GetSession().GetXRCameraLocation(.Longitude + " \n" +
        "Height : "  + XRSessionManager.GetSession().GetXRCameraLocation().Height;
        
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationSuccessful()
    {
        
        Debug.Log(" XR camera's VPS-corrected location after localization : \n" +
        "Latitude : "  + XRSessionManager.GetSession().GetXRCameraLocation().Latitude + " \n" +
        "Longitude : "  + XRSessionManager.GetSession().GetXRCameraLocation().Longitude + " \n" +
        "Height : "  + XRSessionManager.GetSession().GetXRCameraLocation().Height;
        
    }
    
}
```
