## Purpose
RemoteService wraps single RemoteEvent(RE) and RemoteFunction(RF) instances and provides functions similar to Roblox's API for ease-of-use. The goal was to limit RE and RF instances by doing away with the need to create them, provide event ownership through registration-by-string, and allow easy access to all registered REs and RFs for debugging.

## Structure
* ReplicatedStorage
  * Services
    * RemoteService
      * RemoteEvent
      * RemoteFunction


## Contents
### Variables
| Variables |# 
| ----- |
| DEBUG |
| connections |
| bindings |
| setup |

### Functions
| Functions |
| ----- |
| WaitUntilSetup() |
| ClientInit() |
| ServerInit() |
| SendRemoteEventToAllClients(eventName, eventData) |
| SendRemoteEventToClient(player, eventName, eventData) |
| SendRemoteEventToServer(eventName, eventData) |
| BindToRemoteEvent(eventName) |
| UnbindFromRemoteEvent(eventName) |
| InvokeServer() |
| BindToRemoteFunction() |
| UnbindFromRemoteFunction() |
| Destructor() |