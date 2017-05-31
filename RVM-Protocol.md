# Basic Envelope 
````js
{
    topic: string,
    messageId: string,
    payload: any // this is generally an object with at least an `action` key
}
````
# Example call
This one is for `fin.desktop.Application.createFromManifest`
````js
{
    topic: 'applicaiton',
    messageId: 'dcc730ac-5def-42a3-bd6d-5195c08ac43a',
    payload: {
        action: 'launch-app',
        sourceUrl: 'https://myapp.com/config.json',
        data: {
            configUrl: 'https://myotherapp.com/json'
        }
    }
}
````

# Future Runtime <-> RVM integration
The following payload will be sent upon app launch or external adapter connection: 
````js
{
    topic: 'applicaiton',
    messageId: string,
    payload: {
        action: 'license-info',
        sessionId: string,
        parentApp: {
            sourceUrl: string
        },
        sourceUrl: string,
        licenseKey: string,
        client: {
            type: 'dotnet' | 'java' | 'air' | 'node' | 'js',
            version: string,
            pid: number
        }
    }
}
````
