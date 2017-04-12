## External connection "Auth" workflow: 

| Action | Message source | Description |
| :-------------------- | :------------ | :-----------: |
|request-external-authorization | External connection | The external connection Asks the core to be authenticated.|
| external-authorization-response | Runtime core | The runtime core responds with a file and a token, it expects the token be written to the file. |
| request-authorization | External connection| The externalconnection has written the token to the file given and now requests to runtime core to verify. |
| authorization-response | Runtime core | The runtime core has verified that the file has been written with the token and the token corresponds with the uuid given. |


### Sample exchange
##### External connection:
``` javascript
{
  "action": "request-external-authorization",
  "payload": {
    "uuid": "07731541-3ef9-4a50-a3c8-00fcc9ff0eac",
    "type": "file-token",
    "authorizationToken": null
  },
  "messageId": 0
}

```
##### OpenFin core:
``` javascript
{
  "action": "external-authorization-response",
  "payload": {
    "file": "C:\\Users\\rdepena\\AppData\\Local\\OpenFin\\cache\\6.49.11.73-2DC75AD9-6E63-433C-B4E7-9BF8205C95AB",
    "token": "59F900D3-9A67-4DE7-8764-E60DB2C976ED"
  }
}
```

##### External connection:
``` javascript
{
  "action": "request-authorization",
  "payload": {
    "uuid": "07731541-3ef9-4a50-a3c8-00fcc9ff0eac",
    "type": "file-token"
  }
}
```

##### OpenFin core:
``` javascript
{
  "action": "authorization-response",
  "payload": {
    "success": true
  }
}
```

### Inter Application Protocol

#### External connection subscribe:
```javascript
{
    action: 'subscribe',
    payload:
    {
        sourceUuid: '*',
        sourceWindowName: '*',
        topic: 'topic',
        destinationWindowName: undefined
    },
    messageId: 2
}
```

#### Ack payload from OpenFin core:
```js
{
    action: 'ack',
    correlationId: 2,
    payload: {
        success: true
    }
}

```

#### Example message from OpenFin core:
```js
{
    action: 'process-message',
    payload:
    {
        sourceUuid: '7h250lmr42nxsbtjk1xj9n3ik9',
        topic: 'topic',
        destinationUuid: '*',
        message: 'gtgp0wis07rkg7bji85nx9a4i',
        sourceWindowName: '7h250lmr42nxsbtjk1xj9n3ik9'
    }
}
```