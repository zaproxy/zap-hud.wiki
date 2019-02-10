**In Zap Desktop**
* While HUD is turned on, Browser Quick Launch is pressed starting up a browser

**In Browser**
* User navigates to a target web page
* http request is sent

**In ZAP Desktop**
* http request is proxied with no changes
* http response is proxied and ZAP modifies all html responses to include the "injectionHtml.html" source (a single script tag) added right below the openning <body> tag in the response

**In Browser**
* Browser parses the html response
* when the browser parsing reaches the inject script tag it asynchronously requests the javascript file inject.js

**In ZAP Desktop**
* ZAP intercepts the request for the inject.js page and returns it

**In Browser**
* When the browser receives the javascript response, it begins executing the file

**In inject.js**
* the inject.js files checks whether the browser window it was loaded into is the "top window" and if not, does nothing more (this will be for iframes in the target page that get the inject script added)
* generates tabId
* adds postMessage listener
* adds iframes to DOM
* updates URL

**In management.js**
* When the management.html iframe is added to the DOM if loads management.js
* management.js loads a vue copmonent
* on DomContentLoaded event
* if navigator.serviceworker.controller == null (if there is no serviceworker)
* hide all of the display frames (by sending postMessage to inject.js to hide the iframes)
* register the serviceworker
* Waits until the navigator.serviceworker.controller.ready promise resolves to true

**In servieworker.js**
* When the browser registers a serviceworker it loads the script and starts executing
* import javascript files needed
* import tool scripts
* add event listeners
* configured and start the web socket
* browser finishes parsing/executing serviceworker.js file

**In Browser**
* now that serviceworker.js file has been parsed in sends 'install' event to serviceworker

**In serviceworker.js**
* the onInstall event handler is invoked
* the serviceworker caches some files to be served up by the onFetch handler
* the onInstall handler finishes

**In Browser**
* now that the install event has been handled, it sends the 'activate' event to the serviceworker

**In serviceworker.js**
* the onActivate handler is invoked
* the serviceworker run the initializeHud function which sets a bunch of things in indexedDb
* the onActivate handler finishes

**In browser**
* now that the activate event hadn been handled, it sets resolves the navigator.serviceworker.controller.ready promise

**In management.js**
* now that navigator.serviceworker.controller.ready had resolved, it refreshes all of the display frames by sending a postMessage to the inject.js file to  refresh the iframes
* And then does nothing

**In inject.js**
* receiving the postMessage to refresh the iframes, it does so including the management.js file

**In management.js**
* After being refreshed it follows the same first step
* A vue component is created
* serviceworker != null now
* show all display frames (by sending postMessage to inject.js 
* set IS_SERVICEWORKER_REFRESHED so that errors start to be logged
* if its the first time the HUD has been loaded and the welcome screen hasn't been hidden, show the welcome screen
* add postMessage listener from serviceworker and target page
* notify service worker vis postMessage that the target is loaded
* start heart beat loop from managemnt.js to serviceworker