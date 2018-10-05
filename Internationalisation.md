The HUD is completely internationalised, and PRs that introduce hardcoded display strings will be asked to change :)

For i18n we use https://github.com/kazupon/vue-i18n

There should be plenty of examples in both HTML ans JS code, such as:

* `<tab :name="$t('message.history_tool')">`
* `<th style="width: 125px"> {{ $t('message.history_http_message_field_time') }} </th>`
* `var LABEL = I18n.t("scope_tool");`

All of the i18n'ed messages are in the [i18n.js](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/files/hud/i18n.js) file, but you **should not** edit this file manually.

Instead you should add or modify the file [UIMessages.properties](https://github.com/psiinon/zap-hud/blob/master/src/org/zaproxy/zap/extension/hud/resources/UIMessages.properties) and then run the Ant task `generate-i18n-hud`

This is so that we can use our standard ZAP i18n process for i18n'ing the strings using https://crowdin.com/project/owasp-zap

If you want to check to see if the HUD is completely i18n'ed then you can use the Ant task `generate-i18n-hud-test` which regenerates the i18n.js file with all of the strings converted to uppercase.