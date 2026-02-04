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
| SendRemoteEventToAllClients(eventName : string, eventData : any) : () |
| SendRemoteEventToClient(player : string, eventName : string, eventData : any) : () |
| SendRemoteEventToServer(eventName : string, eventData : any) : () |
| BindToRemoteEvent(eventName : string) : RBXScriptSignal |
| UnbindFromRemoteEvent(eventName : string) : () |
| InvokeServer(funcName : string, funcData : any) : any |
| BindToRemoteFunction(funcName : string) : RemoteFunction |
| UnbindFromRemoteFunction(funcName : string) : () |
| Destructor() : () |

## Variables

## Functions