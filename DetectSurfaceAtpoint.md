

public void DetectSurfaceAtpoint(Vector2 screenPosition)

## Description

Performs a server-side raycast from any point in the screen

<b>Note</b> : This function is not available for tier 3
### Parameters
  Name |   Description
----------|---------
screenPosition | Point on screen to raycast from (screen coordinates)

### Events
Event Name |   Description
----------|---------
OnDetectSurfacePointLoading | Event called when `DetectSurfaceAtpoint` request is made to VPS Service
OnCoverageCheckComplete | Event called when `DetectSurfaceAtpoint` request is complete. Returns a GPS position and a normal vector of the surface(buildings, terrains) that is hit by raycast.
OnDetectSurfacePointFailed | Event called when `DetectSurfaceAtpoint` request fails

#### SurfaceDetection.cs

```
using Sturfee.Unity.XR.Core.Session;

public class SurfaceDetection : MonoBehaviour
{  
    if (Input.GetMouseButtonDown(0)) 
    {
        XRSessionManager.GetSession().DetectSurfaceAtPoint(Input.mousePosition);               
    }
}

```

#### SurfaceDetectionHandler.cs

```
using Sturfee.Unity.XR.Core.Events;
using Sturfee.Unity.XR.Core.Models.Location;

public class SurfaceDetectionHandler : MonoBehaviour
{  
    public GameObject HitObject;
    
    private void Awake()
    {                        
        SturfeeEventManager.Instance.OnDetectSurfacePointComplete += OnDetectSurfacePointComplete;
        SturfeeEventManager.Instance.OnDetectSurfacePointLoading += OnDetectSurfacePointLoading;
        SturfeeEventManager.Instance.OnDetectSurfacePointFailed += OnDetectSurfacePointFailed;    
    }

    private void OnDestroy()
    {                        
        SturfeeEventManager.Instance.OnDetectSurfacePointComplete -= OnDetectSurfacePointComplete;
        SturfeeEventManager.Instance.OnDetectSurfacePointLoading -= OnDetectSurfacePointLoading;
        SturfeeEventManager.Instance.OnDetectSurfacePointFailed -= OnDetectSurfacePointFailed;    
    }
    
    private void OnDetectSurfacePointLoading()
    {
        Debug.Log("Raycast in progress...");
    }

    private void OnDetectSurfacePointComplete (GpsPosition gpsPosition, Vector3 normal)
    {    
        Debug.Log("Raycast complete");           
        HitObject = Instantiate(HitObject, XRSessionManager.GetSession().GpsToLocalPosition(gpsPosition) + (0.1f * normal), Quaternion.LookRotation(normal));        
    }

    private void OnDetectSurfacePointFailed()
    {
        Debug.Log("Raycast failed");
    }
}
```
