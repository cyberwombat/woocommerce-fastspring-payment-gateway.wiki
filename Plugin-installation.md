# WooCommerce FastSpring Plugin installation

## Requirements

Hosting server with PHP 5.6.0+ (recommended latest stable version of PHP)
WordPress 4.8 or newer
WooCommerce 3.0 or newer
A FastSpring account

## Plugin installation

Once you’ve obtained the zip file containing the plugin navigate to your WordPress admin dashboard » Plugins » Add New and use the “Upload Plugin” button to upload your plugin. Once done you can activate the plugin.

The settings for the plugin can be found under WooCommerce » Settings » Checkout - look for the FastSpring link under the list of payment methods.

The plugin has a number of fields to fill which will require some setting up of things on the FastSpring side of things so let’s address that right now. As we will be collecting information necessary for the plugin it would be easier for you to keep the WP plugin setting page open while you load your FastSpring dashboard in another tab.

## FastSpring payment methods

FastSpring offers the ability to use either A) the **Popup Storefront** method where users stay on your site and are presented with a popup allowing them to pay or B) the **Web Storefront** method where users are redirected to the FastSpring site to complete their payment. 

Which method you use is up tp you and FastSpring support can assist you in making this decision. Once you’ve decided you’ll be creating a storefront in the FastSpring dashboard.

You’ll now need determine your storefront path in order to enter it in the “Storefront” field of the plugin settings. 

If you’ve selected the **Web Storefront** method then navigate to the FastSpring dashboard » Storefronts » Web Storefronts and make note of the path to your store (ex: mystore.onfastspring.com)

