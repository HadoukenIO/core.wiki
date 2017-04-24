# Procedure For Memory Testing
[Basic Memory Assessment](#BasicMemoryAssessment)

<a name="BasicMemoryAssessment"></a>## Basic Memory Assessment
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

## Listeners and subscriptions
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



## The same but with frames... 

## So whats a leak? 

## So I found a leak... 


## Ricardo Object / testing script 
Because the profiler is constructor based... 
Note the 2 windows instances (we 'allocate' a window) 


## Future automation
 