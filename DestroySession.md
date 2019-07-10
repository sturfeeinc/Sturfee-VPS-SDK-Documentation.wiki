

public void DestroySession ()


## Description

Destroys active Sturfee XRSession

### DestroySessionExample.cs

```
using Sturfee.Unity.XR.Core.Session;

public class DestroySessionExample : MonoBehaviour
{  
    private void Start()
    {
        var xrConfig = new XRSessionConfig();
        XRSessionManager.CreateSessionWithConfig (xrConfig);
    }
    
    private void OnDestroy()
    {
        XRSessionManager.GetSession ().DestroySession ();
    }    
}
```
