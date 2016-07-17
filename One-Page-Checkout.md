The Address Validator extensions listens as the user step through the Billing and Shipping address tabs on the One Page Checkout. When the user clicks Continue after filling out their address information, an Ajax call is made to your server to save their address information. The extension has an observer on this event. The extension then calls the address validation service and return results.

![Popup](https://github.com/ExtensionsStore/Addressvalidator/raw/master/md/popup.png)
