# Procedure For Memory Testing
1. [So What Is A Leak?](#SoWhatIsALeak)
1. [Basic Memory Assessment](#BasicMemoryAssessment)
1. [Listeners And Subscriptions](#ListenersAndSubscriptions)
1. [Long Running Tests](#LongRunningTests)
1. [So I Found A Leak...](#SoIFoundALeak)
1. [Future Improvements](#FutureImprovements)

## So What Is A Leak? <a name="SoWhatIsALeak"></a>
Ideally any unwanted unreleased memory should be considered a leak. Realistically, due to variance in the tooling and imprecise measurements, "very close to no growth" is generally considered acceptable. For example, because we currently cannot snapshot the core (dev tools issues), we must rely on longer running tests to establish that memory grown is acceptable. A few MBs over long periods of time are OK, as long it plateaus in a reasonable range, its the unbounded growth that needs to be treated as a serious issue.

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
1. Sample the memory at 1, 5, 10, 60 mins. Be sure to check the browser memory each time as well. 

Repeat the above with Applications and Notifications

## So I found a leak... <a name="SoIFoundALeak"></a>



## Ricardo Object / testing script 
Because the profiler is constructor based... 
Note the 2 windows instances (we 'allocate' a window) 


## Future automation
There are projects that may enable us to automate these, ideally this is done 
 