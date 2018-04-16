# Site Migration & Launch Plan

* [Final sync of customer accounts from Magento to WooCommerce](https://www.pivotaltracker.com/story/show/155950156)
    * [Remove external MySQL DB access](https://www.pivotaltracker.com/story/show/153111081)
* Full site/account backup of 1upkeyboards.com Magento site data via cPanel.
    * Provide to Pete/Steph for archive on their local machines or cloud storage accordingly.
* [301 Redirects for 1upkeyboards.com/instructions.html to relevant instructions page in WordPress](https://www.pivotaltracker.com/story/show/154316145)
* Connect WooCommerce to clients PayPal for purchasing shipping labels
    * https://www.brianjking.me/wp-admin/admin.php?page=wc-settings&tab=shipping&section=label-settings
* Change WordPress DB table prefix from `wp_`
* [Setup real cronjob for wp_cron once site is launched](https://www.pivotaltracker.com/story/show/155480049)
    * Disable `wp_cron` in `wp-config.php`
    * Setup real cron for calling to `wp_cron` via a more logical and efficient manner than how WP would handle this by default.
* [Allow Search Engine Crawling](https://www.brianjking.me/wp-admin/options-reading.php)
* Header image for PayPal Express Checkout logo `(750x90)`
* Logo image for PayPal express checkout logo `(190x60)` 
* Add Google Analytics Tracking ID
* Pete to load [package sizes](https://www.brianjking.me/wp-admin/admin.php?page=wc-settings&tab=shipping&section=package-settings) to WooCommerce admin.

## Completed Items

* ~~[Update inventory alert email address in WooCommerce](https://www.pivotaltracker.com/story/show/153430710)~~
* ~~[Test for PHP 7.1 conflicts](https://www.pivotaltracker.com/story/show/156315000)~~
* ~~[Connect WooCommerce to clients PayPal account for processing transactions](https://www.brianjking.me/wp-admin/admin.php?page=wc-settings&tab=checkout&section=ppec_paypal)~~
* ~~[Use Google Apps for Sending Email](https://www.pivotaltracker.com/story/show/155480006)~~
* ~~Final documentation [handover](https://github.com/brianjking/1upkeyboard-docs/)~~
