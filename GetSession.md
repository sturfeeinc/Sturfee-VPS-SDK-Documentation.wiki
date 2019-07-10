

public static XRSessionManager GetSession ()

## Description 
Gets the current active Sturfee XR session. Returns Null if no session is created/active.


```
public class GetSessionExample : MonoBenaviour
{
    private void Awake()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady -= OnSessionReady;
    }
    
    private void Start()
    {
        XRSessionConfig xrConfig = new XRSessionConfig();
        XRSessionManager.CreateSessionWithConfig (xrConfig);        
    }
    
    private void OnSessionReady()
    {
        Debug.Log("XR Camera orientation : " + XRSessionManager.GetSession().GetXRCameraOrientation());
        Debug.Log("XR Camera position : " + XRSessionManager.GetSession().GetXRCameraPosition());
    }
}
```
