

public GpsPosition LocalPositionToGps (Vector3 localPosition)

## Description

Converts Unity local position into GPS Coordinates using Sturfee's tile system

#### LocalPositionToGpsExample.cs

```
using Sturfee.Unity.XR.Core.Session;
using Sturfee.Unity.XR.Core.Events;

public class LocalPositionToGpsExample : MonoBehaviour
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
        Vector3 localPosition = new Vector3(10, 20, 30);
        
        Debug.Log("GPS for local position " + localPosition + " equals to \n:" + 
        "Latitude : "  + XRSessionManager.GetSession().LocalPositionToGps().Latitude + " \n" +
        "Longitude : "  + XRSessionManager.GetSession().LocalPositionToGps().Longitude + " \n" +
        "Height : "  + XRSessionManager.GetSession().LocalPositionToGps().Height;
    }     
}
```
