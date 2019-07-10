

public Quaternion GetXRCameraOrientation ()

## Description

Gets orientation in Unity local coordinate system. This position can be set on to XRCamera's `transform.rotation`. 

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
        SturfeeEventManager.Instance.OnLocalizationComplete += OnLocalizationComplete;        
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
        SturfeeEventManager.Instance.OnLocalizationComplete += OnLocalizationComplete;        
    }
    private void OnSessionReady()
    {
        Debug.Log(" XR camera's orientation before localization : "  + XRSessionManager.GetSession().GetXRCameraOrientation());
        XRSessionManager.GetSession().PerformLocalization();
    }
    
    private void OnLocalizationComplete(AlignmentStatus status)
    {
        if(status == AlignmentStatus.Done)
        {
            Debug.Log("XR camera's vps-corrected orientation after localization : "  + XRSessionManager.GetSession().GetXRCameraOrientation());
        }
    }
    
}
```
