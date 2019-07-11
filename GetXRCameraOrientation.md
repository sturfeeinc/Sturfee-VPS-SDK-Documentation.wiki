

public Quaternion GetXRCameraOrientation ()

## Description

Gets orientation in Unity Coordinate System(`UCS`). This is the position that can be set on XRCamera's `transform.rotation`. 

#### GetXRCameraOrientationExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Constants.Enums;

public class GetXRCameraOrientationExample : MonoBehaviour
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
        Debug.Log(" XR camera's orientation before localization : "  + XRSessionManager.GetSession().GetXRCameraOrientation());
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationSuccessful()
    {
       Debug.Log("XR camera's VPS-corrected orientation after localization : "  + XRSessionManager.GetSession().GetXRCameraOrientation());

    }
    
}
```
