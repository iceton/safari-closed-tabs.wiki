Safari doesn't provide a flag to determine whether the current window/tab is in private window mode, but we can detect it in the injected script and pass it back to the global page if needed.

# Detect Safari private window with sessionStorage

In a private window, sessionStorage exists, but if you try to set an item...

```javascript
> sessionStorage.setItem('item', 1);
! Error: QuotaExceededError: DOM Exception 22
```

So set a flag in the injected script if the current tab is in a private window.

```javascript
var isPrivateWindow = false;

// test whether window is private - setItem will error if so
try {
    sessionStorage.setItem("privateTest", 1);
    sessionStorage.removeItem("privateTest");
}
catch(ex) {
    isPrivateWindow = true;
}
```

You can do this with localStorage too, but since session expires automatically...

# Getting private status in global page

On the global page, listen for tab activation and send a message asking the injected script to test private.
```javascript
function testPrivate() {
    if (safari.application.activeBrowserWindow.activeTab.page) { // page can be undefined if not loaded
        safari.application.activeBrowserWindow.activeTab.page.dispatchMessage("testPrivate", null);
    }
}

safari.application.addEventListener("activate", testPrivate, true);
```

In the injected script, listen for a message from the global page requesting the private flag (set above in the try/catch).

```javascript
safari.self.addEventListener("message", function(msgEvent) {
    safari.self.tab.dispatchMessage("private", isPrivateWindow);
}, false);
```

Finally, back on the global page, listen for the message from the injected script and set a private flag.

```javascript
var isActiveTabPrivate = false;

function receiveMessage(msgEvent) {
    // set private flag if active tab is private
    if (msgEvent.name === "private") {
        isActiveTabPrivate = msgEvent.message;
    }
}
```

Now you can tell whether the active tab is in a private window!