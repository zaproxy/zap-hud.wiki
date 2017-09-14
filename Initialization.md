A Summary of the main componenets and how they are initialized.

Work in progress - please update to add/remove/correct anything!

* [injectionHtml.html](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/injectionHtml.html)
  * Injected into every HTML page by the HUD when the HUD is switched on
  * Only runs on the top frame
  * Loads inject.js
  * Creates management iframe
  * Has inline HTML:( Can we remove this??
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
* [management.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/management.js)
  * Starts serviceworker.js
  * Starts pollWorker.js
  * Receives events from the serviceworker which proves access to it to the tools
    * refreshTarget
    * increaseDataPollRate
    * decreaseDataPollRate
    * showTimeline
    * hideTimeline
* [serviceworker.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/serviceworker.js)
  * A ServiceWorker
  * Loads all of the tools (currently hardcoded)
  * Only way to interact with tools?
* [pollWorker.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/pollWorker.js)
  * A WebWorker
  * Polls the HUD for updates
  * Posts the messages to management.js which posts them to the serviceworker
