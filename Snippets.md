# Snippets
Snippets are a useful feature of VS Code that can save you time typing or copy/pasting some text from another file.

The snippet menu can be opened by pressing <kbd>Ctrl</kbd>+<kbd>Space</kbd> by default. Different options can be chosen by using the arrow keys and selected by pressing <kbd>Enter</kbd>. After selecting a snippet, press <kbd>Tab</kbd> to tab between the editable text fields of the snippet (the text can be edited like normal afterwards).

## Config
Snippets for config are available for both the C++ and [HEMTT](https://marketplace.visualstudio.com/items?itemName=BrettMayson.hemtt)'s "Arma Config" language.

1. CfgPatches
   - A full CfgPatches class and include for `script_component.hpp`
2. CfgPatches (Subaddon)
   - This is the same as the regular CfgPatches snippet, but also includes `addonRootClass = QUOTE(ADDON);` and `requiredAddons[] = {QUOTE(ADDON)};`.

A video demonstration of these snippets can be found [here](https://github.com/DartsArmaMods/LazyArmaDev/raw/refs/heads/main/extras/assets/snippetsConfig.mp4)*. GitHub will not embed these videos, this is the best I can do.

*Note that video may not demonstrate all currently available snippets.

## SQF
There are also snippets available for the SQF language, with the main ones being for function headers.

1. ACE Function Header
   - A function header following ACE's formatting
2. CBA Function Header
   - A function header following CBA's formatting
3. `CBA_settingsInitialized` event handler
   - A CBA custom event handler for when CBA settings have fully initialized.

A video demonstration of these snippets can be found [here](https://github.com/DartsArmaMods/LazyArmaDev/raw/refs/heads/main/extras/assets/snippetsSQF.mp4)*.

*Note that video may not demonstrate all currently available snippets.