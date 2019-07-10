_class in Sturfee.Unity.XR.Core.Features_

## Description
Provides some methods to check the Sturfee subscription details

## Public Methods 

Method | Description | Returns
------------ | -------------|------------
GetSubscriptionInfo | Returns the subscription details for the provided token. | `SturfeeSubscriptionInfo` object
GetSubscription | Validates the subscription details with the server | `UnityWebRequest` request made to server
OnResponse | Parses the response from the server and calls appropriate callbacks passed in with `GetSubscription` call | `void`



