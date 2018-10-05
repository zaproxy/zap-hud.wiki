To install the HUD:
1. [Install](https://github.com/zaproxy/zaproxy) and start ZAP.
2. Click the ![Manage Add-ons](https://github.com/zaproxy/zaproxy/blob/develop/src/resource/icon/fugue/block.png)_Manage Add-ons_ button.
3. Select the _Marketplace_ tab and search for "HUD".
4. Select the add-on titled "HUD - Heads Up Display" and press _Install Selected_.

The HUD plugin should now be installed in ZAP.

***

### Troubleshooting Pointers
When things go wrong, try starting ZAP from console and checking for any error messages. For example:

- Console shows error messages similar to the following:

`WARN org.zaproxy.zap.extension.api.API  - Request to API URL https://cdns.us1.gigya.com/zapCallBackUrl/-8111380956573237837?zapfile=inject.js from 192.168.1.1 not permitted`

~~Make sure your API options are set to allow requests from the correct IP addresses. In ZAP, open the "Tools" menu > Options > API, and modify the "Addresses permitted to use the API" appropriately~~

**Dont do the above!** It breaks the HUD security model. If you hit this issue then please raise an issue giving full details of how the problem can be reproduced.

- Console shows error messages similar to the following:

`WARN org.zaproxy.zap.extension.hud.HudAPI  - Failed to access script libraries/alertify.js via the script extension`

Make sure that you a "HUD" entry in the ZAP scripts tab as shown below:

![script_tab](https://github.com/dvas0004/zap-hud/blob/master/doc/img/script_tab.png?raw=true)

If not, and you've just installed HUD, try restart ZAP. Alternatively, try to copy the "hud" directory from this repository (found under `/src/org/zaproxy/zap/extension/hud/files` to the ZAP profile directory. For example, in *nix systems:

`cp -r [path_to_downloaded_repo]/src/org/zaproxy/zap/extension/hud/files/hud ~/.ZAP/`

Restart ZAP.


- HUD doesn't show up in browser even though it's enabled. You open browser devtools and see a bunch of similar errors:

![dev_tools_error](https://github.com/dvas0004/zap-hud/blob/master/doc/img/dev_tools_errors.png?raw=true)

This is the result of running HUD in dev mode, but the browser CSP is preventing unsafe eval for your own protection. HUD allows you to strip CSP headers during development by:

`ZAP > Tools Menu > Options > HUD`

Enable development mode and "allow unsafe evals"
