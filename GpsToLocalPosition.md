

public Vector3 GpsToLocalPosition (GpsPosition gps)

## Description

Converts GPS position into local coordinates using Sturfee's tile system

#### GpsToLocalPositionnExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;

public class GpsToLocalPositionExample : MonoBehaviour
{  
    private void Awake()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady -= OnSessionReady;
    }
    
    private void OnSessionReady()
    {        
    
        GpsPosition gps = new GPSPosition();
        gps.Latitude = 37.12345
        gps.Longitude = -121.12345
        gps.Height = 37.12345;
        
        Debug.Log("GPS (" + gps.Latitude + ", " +  gps.Longitude + ") in unity local coordinate system equals to : + XRSessionManager.GetSession().GpsToLocalPosition(gps);
    }
      
    
}
```
