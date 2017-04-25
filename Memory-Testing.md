# Procedure For Memory Testing
1. [So What Is A Leak?](#SoWhatIsALeak)
1. [Basic Memory Assessment](#BasicMemoryAssessment)
1. [Listeners And Subscriptions](#ListenersAndSubscriptions)
1. [Long Running Tests](#LongRunningTests)
1. [Configuration Considerations](#ConfigurationConsiderations)
1. [So I Found A Leak...](#SoIFoundALeak)
1. [Future Improvements](#FutureImprovements)

## So What Is A Leak? <a name="SoWhatIsALeak"></a>
Ideally any unwanted unreleased memory should be considered a leak. Realistically, due to variance in the tooling and imprecise measurements, "very close to no growth" is generally considered acceptable. For example, because we currently cannot snapshot the core (dev tools issues), we must rely on longer running tests to establish that memory grown is acceptable. A few MBs over long periods of time are OK, as long it plateaus in a reasonable range. Its the unbounded growth that needs to be treated as a serious issue.

## Basic Memory Assessment<a name="BasicMemoryAssessment"></a>
* Start with an empty app and open the dev tools. 
* From the Profile tab select Take Heap Snapshot. This will implicitly trigger a garbage collection event then take a heap snapshot. ![dev-tools image](images/dev-tools.png). 
* Take note of the memory usage in the browser / gup process ([process explorer](https://technet.microsoft.com/en-us/sysinternals/processexplorer.aspx) works well for this) ![dev-tools image](images/proc-exp.png). 
* Create 10 child windows, you can do this from the console:
````js 
var numWins = 10;
var wins = [];

while (numWins--) {
    let win = new fin.desktop.Window({
        name: '' + numWins, 
        autoShow: true, 
        url: location.href
    }, () => {
        wins.push(win);
        console.log('win created');
    })
}
````
* Take another snapshot ![dev-tools image](images/dev-tools-after-wins.png)
* Close the windows `wins.forEach(w => w.close())`
* Take another snapshot and ensure that the memory approximately back to the original snapshot.  ![dev-tools image](images/dev-tools-after-closed.PNG)
* Check the browser / gpu at this time as well. 

If all is well, repeat the prior test substituting Applications for Windows: 
````js
var numApps = 10;
var apps = [];

while (numApps--) {
    let app = new fin.desktop.Application({
        name: '' + numApps,
        uuid: '' + numApps,
        autoShow: true,
        url: location.href
    }, () => {
        app.run(() => {
            apps.push(app);
            console.log('app created');
        })
    })
}

// take measurement 

apps.forEach(app => app.close())
````

Then again but with Notifications:

````js
// take measurement 

while (notesNum--) {
    // the notes will close themselves 
    new fin.desktop.Notification({
        timeout: 1000,
        url: location.href
    });
}

// take measurement after all closed 
````

## Listeners And Subscriptions <a name="ListenersAndSubscriptions"></a>
If all is well at this point, the next thing to look at is our InterApplicationBus and event listeners. 

* In a similar fashion to the preceding tests record a baseline measurement. 
* In a child window, subscribe to an InterApplicationBus topic. To ensure that you are getting a measurable delta in memory, it is helpful to close over some large object to make it certain that additional memory is allocated and subsequently feed. For example
````js
var fiveMegs = new ArrayBuffer(5e6);

fin.desktop.InterApplicationBus.subscribe('*', 'asdf', () => {
    console.log(fiveMegs.byteLength);
});
```` 
* Take snapshot
* Close child
* Take snapshot ensuring that the memory has returned back to its original level 

If All is well, repeat the prior test substituting the InterApplicationBus for listeners on Window and Application, for example (from a child): 
````js
var uuid = fin.desktop.Window.getCurrent().uuid;
var parent = fin.desktop.Window.wrap(uuid, uuid);
parent.addEventListener('bounds-changed', /*  Heavy listener here*/ );
````

## Long Running Tests <a name="LongRunningTests"></a>
Smaller leaks (such as strings in maps not being cleaned up, functions that do not retain much additional memory) may be quite difficult to detect at such small window volumes. In order to sniff out these leaks it is often useful to run longer running tests that create and destroy large numbers of windows over a long period of time.

1. Take a baseline measurement as before
1. Start an interval that creates / destroys Windows
````js
// for windows
setInterval(()=>{
    var a = new fin.desktop.Window({name: ''+Math.random(), url: location.href, autoShow: true});
    setTimeout(()=>{
        a.close();
    },2000);
}, 3000);
````
1. Sample the memory at 1, 5, 10, 60 mins. Be sure to check the browser memory each time as well. 

Repeat the above with Applications and Notifications

## Configuration Considerations <a name="ConfigurationConsiderations"></a>
Consider the page that you are using to test. Does it have an `iframe`? If not, test the above with a page that contains one or more `iframes`. Were the child windows CORS? If not, test the a above with CORS urls. Were the `iframes` CORS? What happens if the pages that you load navigate before they close? What about if they navigate back? What if the `iframes` in a cross domain window navigates before the window itself closes or navigates? Can you think of any other cases that may cause issues? Do you see any patterns when they are issues? Document any findings here. Does automating this start to make more sense with this many configurations?  

## So I found a leak... <a name="SoIFoundALeak"></a>
Investigate a bit. Can you identify the source using the [3 snapshot technique](https://addyosmani.com/blog/taming-the-unicorn-easing-javascript-memory-profiling-in-devtools/) or similar? Raise the issue with the team. Update any associated Jira tickets. Create a Jira ticket if one does not exist. 

**LEAKS ARE RELEASE BLOCKERS**


## Future Improvements <a name="FutureImprovements"></a>
There are projects that may enable us to automate these, ideally this becomes an automated part of our dev process. 

If you can think of any improvements to the process, please add to this doc / discuss with the team. 

Everyone should keep memory leaks top of mind when adding / editing / reviewing code. For example: If you add a listener anywhere ensure that it will be released when no longer needed. If you making references to remote windows, ensure that you are cleaning the ref when the window closes. OpenFin apps may run for days, leaks WILL create issues for us if we are not vigilant. 
 