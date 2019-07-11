

public Vector3 GetXRCameraPosition ()

## Description

Gets position in Unity Coordinate System(`UCS`). This is the position that can be set on XRCamera's `transform.position`. 
XRCameraPosition is the representation of XRCamera's spatial space position(lat, long) in `UCS`. To get XRCamera's position in Spatial space refer to ([`GetXRCameraLocation()`](GetXRCameraLocation))

Before any localization is performed, GetXRCameraPosition() returns position provided by GpsProvider's GPS position(converted into `UCS`). After localization is performed/complete, GetXRCameraPosition() will return VPS-corrected GPS position(converted into `UCS`).

__Note__ : If a session is initialized with ArKit/Arcore, GetXRCameraPosition() will add relative position received from ArKit/ArCore tracking

### For Example : 

  Let's say our device is at GPS: 37.12345, -121.12345 whose equivalent `UCS` position is (35, 86). 

After localization, we get corrected GPS from SDK which is , let's say 37.12456, -121.12456, which when  converted into `UCS` becomes (41, 81)
  
  At any point if we move 5 meters to right and 10 meters forward, i.e., we move by a relative position of(5, 10) then
   1. __Without ArKit/ArCore__ : Without ArKit/ArCore phone cannot determine this relative position so the position returned by GetXRCameraPosition() will always be (35, 86) before localization and (41, 81) after localization.
   2. __With ArKit/ArCore__ : With ArKit/ArCore phone can track the relative position so the position returned by GetXRCameraPosition() will  be (35, 86) + (5, 10) = (40, 96) before localization and (41, 81) + (5,10) = (46, 91) after localization

#### GetXRCameraPositionExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Constants.Enums;

public class GetXRCameraPositionExample : MonoBehaviour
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
        Debug.Log(" XR camera's position before localization : "  + XRSessionManager.GetSession().GetXRCameraPosition());
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationSuccessful()
    {
            Debug.Log("XR camera's VPS-corrected position after localization : "  + XRSessionManager.GetSession().GetXRCameraPosition());
        
    }
    
}
```
