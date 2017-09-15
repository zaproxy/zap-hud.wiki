Every HUD tool is imported into the service worker when the service worker is restarted. This means that each tool script runs **as** the service worker, with access to the same features and held by the same restrictions.
Every HUD tool has a similar structure.

### Module Pattern
Each HUD tool is wrapped in the [module pattern](http://www.christianheilmann.com/2007/08/22/again-with-the-module-pattern-reveal-something-to-the-world). Because each tool runs within the service worker, the module pattern allows each tool to have private variables and functions, while still allowing them to expose specified variables and functions.

```
var Scope = (function() {
  var privateVar = "private";
  var publicVar = "public"

  function privateFunction() {
     ...
  }
  
  function publicFunction() {
     ...
  }

  return {
    pubVar: publicVar,
    pubFunc: publicFunction
  };
})();
```

### Tool Constants
Every tool will start with a very similar set of constants at the top of the module. These constants (to one day be added from a config file, hopefully) define some basic information that is commonly used across tools. This data is defined so as to be used throughout the source of the tool.

* **NAME**: This is the name of the tool used when identifying the tool within the source. The name is the key used to when storing the tool data in IndexedDB, as well as the key used in the service worker _tools_ object.
* **LABEL**: This is how the tool will be labeled on the HUD button. It will typically be similar to the NAME.
* **DATA**: This is what will be shown when the HUD button is hovered over and expanded. It should provide helpful information about what the tool is doing, without clicking on it.
* **ICONS**: These are the names of the files used as images on the HUD button. Sometimes there only needs to be a single image, sometimes multiple.
* **DIALOG**: Often tools will need to prompt the user about some sort of action or communicate information. Those strings should be stored here.

```
var Scope = (function() {
  var NAME = "scope";
  var LABEL = "Scope";
  var DATA = {};
    DATA.IN = "In";
    DATA.OUT = "Out";
  var ICONS = {};
    ICONS.IN = "target.png";
    ICONS.OUT = "target-grey.png";
  var DIALOG = {};
    DIALOG.IN = "Remove current domain from scope?";
    DIALOG.OUT = "Add current domain to scope?";

...
```

### initializeStorage
After the constants are defined, every tool has an initializeStorage function that stores the state of the tool in indexeddb. This state can be accessed via the getTool function and saved via the saveTool function in utils.js. All tools have similar state variables.

* **name**: the NAME of the tool
* **label**: the LABEL of the tool
* **data**: the data to display on the button
* **icon**: which icon to display on the button
* **isSelected**: a boolean whether the tool has been selected and added to a panel
* **panel**: a string indicating which panel the tool has been selected to

In the Scope example below, there is an additional property **urls** which is specific to the Scope tool. Tools will often have state information it needs to track which would be added here.

```
... 
function initializeStorage() {
  var tool = {};
  tool.name = NAME;
  tool.label = LABEL;
  tool.data = DATA.OUT;
  tool.icon = ICON.OUT;
  tool.isSelected = false;
  tool.panel = "";
  tool.urls = [];

  saveTools(tool);
}
...
```