If you experience an issue running the plugin refer to this document to see if your issue is addressed. Please first open the developer console and note any errors in red. View [instructions](https://webmasters.stackexchange.com/a/77337/65893) to open the console for various browsers.

As the data is sent to FS in the form of JavaScript it is helpful to inspect the payload sent. Normally this data is encrypted but by setting [SCRIPT_DEBUG](https://codex.wordpress.org/Debugging_in_WordPress#SCRIPT_DEBUG) to true the payload will be sent unencrypted and debug information will be dumped to console. The payload itself can be inspected by looking for this line in the console: `[FastSpring API] Input`. One of these lines, when expanded, will have the `secure` object which is the payload sent to FS.

## Popup doesn't open
If the popup appears to open and close immediately it's often due to a `payload-invalid` error. You can open your [developer console](https://webmasters.stackexchange.com/questions/8525/how-do-i-open-the-javascript-console-in-different-browsers) and look for errors. You may see something like this in red:

    [FastSpring API] (!) Error: Error received:  – 400 – "payload-invalid"

This is usually an indication that your settings in the plugin setup are incorrect. Specifically double check the following fields:
* Private Key
* Storefront
* Access Key

If any of these are invalid it will yield such an error. Ensure your storefront does not have a protocol (http://) or ending slashes/spaces. 

## ERR_CERT_COMMON_NAME_INVALID 

This error stems from an invalid storefront path. Ensure this path is correct.

## Webhooks failing

Sometimes FastSpring encounters issue creating a secure connection for webhooks. If webhooks are failing some of the time try changing your webhook URL from `https` to `http`.