# Bottom-Drawer

The bottom-drawer is a panel inserted at the bottom of webpages that logs different events happening during navigation in a page.

As for now, the following tabs appear in the bottom-drawer:
  * History
  * Local Storage

Furthermore, using [pamplemousse/zap-hud's bottom-drawer branch](https://github.com/Pamplemousse/zap-hud/tree/bottom-drawer), the following tab is added:
  * DOMEvents


## History

List of HTTP interactions (request verb, URL endpoint and related response status) initiated by the page, from the most recent to the oldest.


## Local Storage

**TODO**

Contains static placeholders.
Real content is yet to be defined.


## DOMEvents

Stream of events happening in a webpage.
Needs [the bundled tracker](https://github.com/mozilla-services/zap-modern/tree/master/tracker) to be in zap-hud's files.

The tracker is injected in the target domain.

It uses `window.postMessage` to report to the HUD.
```javascript
window.postMessage(
  { 'action': 'appendEvent',
    'content': message,
    'secret': '<<ZAP_SHARED_SECRET>>' },
  document.defaultView.origin
);
```

The presence of `<<ZAP_SHARED_SECRET>>` is checked by the HUD to ensure that the received message is trustworthy.
This `<<ZAP_SHARED_SECRET>>` is replaced by the actual shared secret during the injection of the script into the webpage (see [HudAPI.java](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/HudAPI.java#L245-L248)).