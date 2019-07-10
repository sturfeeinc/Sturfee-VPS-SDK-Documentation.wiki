 



public static void CreateSessionWithConfig (XRSessionConfig config)


## Description 
Start a new XR Session with the defined configuration

### Parameters
  Name |   Description
----------|---------
config | Configuration needed to create Sturfee XR session


### Events
Event Name |   Description
----------|---------
OnSessionReady | Fires when Sturfee XR Session is initialized and ready
OnSessionFailed | Fires when Sturfee XR Session initialization fails. Returns with error message.

```
public class SessionExample : MonoBenaviour
{
    public ImuProviderBase ImuProvider;
    public GpsProviderBase GpsProvider;
    public VideoProviderBase VideoProvider;

    private void Awake()
    {
        SturfeeEventManager.Instance.OnSessionReady += OnSessionReady;
        SturfeeEventManager.Instance.OnSessionFailed += OnSessionFailed;
    }
    
    private void OnDestroy()
    {
        SturfeeEventManager.Instance.OnSessionReady -= OnSessionReady;
        SturfeeEventManager.Instance.OnSessionFailed -= OnSessionFailed;
    }
    
    private void Start()
    {
        XRSessionConfig xrConfig = new XRSessionConfig();
        
        xrConfig.ImuProvider = ImuProvider;
        xrConfig.GpsProvider = GpsProvider;
        xrConfig.VideoProvider = VideoProvider;

        XRSessionManager.CreateSessionWithConfig (xrConfig);
    
    }
    
    private void OnSessionReady()
    {
      Debug.Log("Session is Ready");
    }

    private void OnSessionFailed (string error)
    {
        Debug.Log("Session Intialization failed : " + error);
    }
}
```
