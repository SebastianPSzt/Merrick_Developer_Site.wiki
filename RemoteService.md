
***
## Purpose
RemoteService wraps single RemoteEvent(RE) and RemoteFunction(RF) instances and provides functions similar to Roblox's API for ease-of-use. The goal was to limit RE and RF instances by doing away with the need to create them, provide event ownership through registration-by-string, and allow easy access to all registered REs and RFs for debugging.

## Structure
* ReplicatedStorage
  * Services
    * RemoteService
      * RemoteEvent
      * RemoteFunction


## Summary
| Variables |
| ----- |
| DEBUG |
| connections |
| bindings |
| setup |

| Functions |
| ----- |
| WaitUntilSetup() : () |
| ClientInit() : () |
| ServerInit() : () |
| SendRemoteEventToAllClients(eventName : <u>string</u>, eventData : <u>any</u>) : <u>()</u> |
| SendRemoteEventToClient(player : <u>string</u>, eventName : <u>string</u>, eventData : <u>any</u>) : <u>()</u> |
| SendRemoteEventToServer(eventName : <u>string</u>, eventData : <u>any</u>) : <u>()</u> |
| BindToRemoteEvent(eventName : <u>string</u>) : <u>RBXScriptSignal</u> |
| UnbindFromRemoteEvent(eventName : <u>string</u>) : <u>()</u> |
| InvokeServer(funcName : <u>string</u>, funcData : <u>any</u>) : <u>any</u> |
| BindToRemoteFunction(funcName : <u>string</u>) : <u>RemoteFunction</u> |
| UnbindFromRemoteFunction(funcName : <u>string</u>) : <u>()</u> |
| Destructor() : <u>()</u> |

## Variables

## Functions