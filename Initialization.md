A Summary of the main componenets and how they are initialized.

Work in progress - please update to add/remove/correct anything!

* [injectionHtml.html](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/injectionHtml.html)
  * Injected into every HTML page by the HUD when the HUD is switched on
  * Only runs on the top frame
  * Loads inject.js
  * Creates management iframe
  * Has inline HTML:( Can we remove this??
    * _The inline js you mean? That was added to load the HUD quicker. It will get parsed before the entire target body and doesn't need to wait for inject.js to load._
* [inject.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/inject.js)
  * Runs on the target domain
  * This keeps running in the page
  * Receives events from the ZAP domain:
    * showPanel
    * showTimeline
    * hideTimeline
    * showMainDisplay
    * hideMainDisplay
    * expandPanel
    * …
  * Creates main-display
  * Will have any functions that need to run in the target domain.
    * i.e. analyzing the target page, adding images, markup, etc...
* [management.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/management.js)
  * Initialized serviceworker.js - this only happens once, ever, unless there is new HUD code, which will then cause the service worker to [update](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers#Basic_architecture)
  * Starts pollWorker.js
  * Passes messages from the service worker to the pollWorker to do actions such as:
    * refreshTarget
    * increaseDataPollRate
    * decreaseDataPollRate
    * showTimeline
    * hideTimeline
* [serviceworker.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/serviceworker.js)
  * A ServiceWorker
  * Loads all of the tools (currently hardcoded)
  * Only way to interact with tools?
    * _the tools are organized in different files, but all are imported into the service worker, and so run **as** the service worker. Any frame can send/receive postMessages to/from the service worker (all of the tools)_
* [pollWorker.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/pollWorker.js)
  * A WebWorker
  * Polls the HUD for updates
  * Posts the messages to management.js which posts them to the serviceworker
