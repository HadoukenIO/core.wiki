# iframes in OpenFin

An `iframe` represents an embedded `html` page within a parent `html` page. Because this embedded page has it own `DOM` and global context (which may or may not be linked to that of the parent), it represents a unique endpoint as an OpenFin connection. `iframes` may be generated dynamically, or be present on initial page load and each non CORS `iframe` has the OpenFin API injected. 

In order to be able to directly address this context for eventing and messaging purposes, it needs a unique `uuid` `name` pairing. For OpenFin applications and windows this is provided via a configuration object, but there is no configuration object for `iframes`. In OpenFin, a call to `window.open` outside of our Window API returns a new window with a new random guid assigned for the name. As of OpenFin 7, each `iframe` can optionally be assigned a random guid to represent its name.
 
## `iframe` Connection Scenarios   
### When you want to use the parent's identity
If you are primarily operating from within an iframe, where it is expected that the containing page is not going to be using the OpenFin API, you should set the `frameConnect` property in your app's config to 'last'. This allows the last context (`iframe`) to connect for that window and ack on behalf of the main window. This means it uses the name that was provided in the app or window's configuration object. 

### When you want identities for each `iframe`
If you want both the parent context and any number of `iframes` to all concurrently be able to use the OpenFin API set your `frameConnect` property option to 'all' (this is also the default). The `all` setting assigns a name to each of the `iframes`. This name can be obtained via the global `name` property from within the `iframe` context, or from the OpenFin window object that represents the current window inside the `iframe` context,  `fin.desktop.Window.getCurrent().name`. Coming in OpenFin 7.

### When you don't want any `iframes` to connect
Setting the `frameConnect` property in you app's or windows manifest to 'main-window' prevents any `iframes` on the page from being able to use the OpenFin API.

## Calls that are invalid for `iframes`
Widowing such as `moveTo` or `show` calls do not make sense for `iframes`.

## Common error message
If you see the following error message: 

`API access has been superseded by another frame in this window.` 

It most likely either means that there are multiple `iframes` running concurrently with the `frameConnect` set to the default of `last` and a frame has connected after the one that has just errored, or `frameConnect` is set to 'main-window' and you are trying to connect via an `iframe`. 
