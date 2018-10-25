# Bottom-Drawer

The bottom-drawer is a panel inserted at the bottom of webpages that logs different events happening during navigation in a page.

As for now, the following tabs appear in the bottom-drawer:
  * History
  * Storage

Furthermore, using [pamplemousse/zap-hud's bottom-drawer branch](https://github.com/Pamplemousse/zap-hud/tree/bottom-drawer), the following tab is added:
  * DOMEvents


## History

List of HTTP interactions (request verb, URL endpoint and related response status) initiated by the page, from the most recent to the oldest.


## Storage

Stream of interactions with Storage happening on a page.

_Needs [the bundled tracker](https://github.com/mozilla-services/zap-modern/tree/master/tracker) to be in zap-hud's files._


## DOMEvents

Stream of events happening in a webpage.

_Needs [the bundled tracker](https://github.com/mozilla-services/zap-modern/tree/master/tracker) to be in zap-hud's files._


## Dependencies

For the DOMEvents and Storage tabs, ["the tracker"](https://github.com/mozilla-services/zap-modern/tree/master/tracker) is required.

The presence of `<<ZAP_SHARED_SECRET>>` is checked by the HUD to ensure that the received message is trustworthy.
This `<<ZAP_SHARED_SECRET>>` is replaced by the actual shared secret during the injection of the script into the webpage (see [HudAPI.java](https://github.com/psiinon/zap-hud/blob/master/src/main/java/org/zaproxy/zap/extension/hud/HudAPI.java#L245-L248)).