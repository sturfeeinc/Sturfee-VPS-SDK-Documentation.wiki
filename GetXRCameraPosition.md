

public Vector3 GetXRCameraPosition ()

## Description

Gets position in Unity local coordinate system. This position can be set on to XRCamera's `transform.position`. 
This position is the representation of XRCamera's spatial space(lat, long) position into Unity space position. To get XRCamera's position in Spatial space refer to `GetXRCameraLocation()[TODO: Link]`

Before any localization is performed, GetXRCameraPosition() returns the position provided by GpsProvider's GPS position(converted into Unity space). After localization is performed/complete, GetXRCameraPosition() will return the vps-corrected GPS position(converted into Unity space).

__Note__ : If a session is initialized with ArKit/Arcore, GetXRCameraPosition() will add the relative position received from ArKit/ArCore tracking

For Example : 
  Lets say my device is at GPS: 37.12345, -121.12345 which when converted to unity local space returns (35, 86) and after localization the corrected GPS is 37.12456, -121.12456 which in unity local space is (41, 81)
  
  At any point if I move 5 meters to right and 10 meters forward, i.e., I move by a relative position of(5, 10) then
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
        SturfeeEventManager.Instance.OnLocalizationComplete += OnLocalizationComplete;        
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
        SturfeeEventManager.Instance.OnLocalizationComplete += OnLocalizationComplete;        
    }
    private void OnSessionReady()
    {
        Debug.Log(" XR camera's position before localization : "  + XRSessionManager.GetSession().GetXRCameraPosition());
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationComplete(AlignmentStatus status)
    {
        if(status == AlignmentStatus.Done)
        {
            Debug.Log("XR camera's vps-corrected position after localization : "  + XRSessionManager.GetSession().GetXRCameraPosition());
        }
    }
    
}
```
