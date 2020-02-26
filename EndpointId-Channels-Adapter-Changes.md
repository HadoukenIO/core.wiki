The js-adapter and core changes can be seen here: https://gitlab.com/openfin/core/-/merge_requests/1258/diffs

In the newest v.50 release, we will be updating the Channel API to give Client Connections a unique identifier, called an `endpointId`. This allows multiple Clients in the same context to connect to a single Provider, and also allows for a Provider and Client in the same context. 

Clients don't have to handle the `endpointId`s manually, but if a Provider would like to dispatch directly to a single Client on a context, they must include `endpointId` in the `to` field of the dispatch.

From an adapter perspective, this requires changes, especially in `processChannelMessage`, the function that receives the `dispatch` call. Previously, only one connection at a time could be registered for a `channel`, so you would simply process the incoming action for whatever `channelId` was coming in. However, because we can have multiple connections, there are two primary changes that need to be made:

### **A) Create new maps for Clients, Providers, and Legacy Connections**
### **B) Route to the proper map depending on the `intendedTargetIdentity`**

I'll explain them below

-----

#### **A) Create new maps for Clients, Providers, and Legacy Connections**
In the js-adapter, we now maintain 3 maps.

_providerMap: Map<string, ChannelProvider>_
 - Here, we map the `channelId` to the instance of the ChannelProvider. This is set in the `create` call. 

_clientMap: Map<string, ChannelClient>_
 - Here, we map the `endpointId` to the instance of the ChannelClient. This is set in the `connect` call. 

_endpointIdMap: Map<string, string>_
 - Here, we map `${channelId}/${uuid}/${name}` to the `endpointId`. This is for dispatch calls that come in without an `endpointId`, a.k.a. dispatches from a Legacy Provider. This is set in the `connect` call.

-----

#### **B) Route to the proper map depending on the `intendedTargetIdentity`**
In `processChannelMessage`, we determine what bus (ChannelClient or ChannelProvider) to hit based on the `intendedTargetIdentity`. 
- If `intendedTargetIdentity.channelId`, that means this message is coming from the Client, so we are the Provider. Pull from `providerMap`.
- If `intendedTargetIdentity.endpointId`, that means this message is coming from the Provider, so we are the Client. Pull from `clientMap`.
- If neither, that means this message is coming from an old Provider, so we are the Client. Use the `endpointIdMap` to pull from `clientMap`. 

Thus, depending on the sender, `intendedTargetIdentity` will fulfill this shape:

> intendedTargetIdentity: {

>     uuid: string, 

>     name: string, 

>     channelId?: string, 

>     endpointId?: string

> }
