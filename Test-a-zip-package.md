Here's how to install Vimium C from a zip package:

* unzip the zip file into an empty folder
* if on a Chromium-based browser, open `chrome://extensions/` and enable the "developer mode"
* if on Firefox, open `about:debugging#/runtime/this-firefox` manually
* click the "load extension" button and select the extension folder (Chromium) or `manifest.json` (Firefox)

#### Note

* if Firefox restarts, then such debugging extensions will disappear because of limitations of Firefox
* if Chrome restarts, it will always show a warning for debugging extensions
* debugging extensions **won't get any update**, so you may need to **remove it and reinstall Vimium C from web stores**