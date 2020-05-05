# Mirror

Our project the high level networking API [Mirror](https://assetstore.unity.com/packages/tools/network/mirror-129321#description). It is based upon Unity's deprecated UNet API.

For a basic overview on networking with Mirror read [this](https://mirror-networking.com/docs/General/index.html)

In Mirror the code base for the client and the server are one. Where the code is executed depends on the following tags:

- [Server] / [Client] tags can be used for the server-only and client-only parts.
- [Command] are used for Client->Server
- [ClientRpc] / [TargetRpc] for Server->Client communication.
- [SyncVar]s and SyncLists are used to automatically synchronize state.

This tutorial provides a [basic introduction](https://www.youtube.com/watch?v=5LhA4Tk_uvI) to networking with Mirror and documentation can be found [here](https://mirror-networking.com/docs/)

