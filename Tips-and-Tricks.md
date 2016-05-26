###Use a custom login page

The default WordPress login page is found at `wp-login.php`. To use a custom login page when SSO is enabled, enter the path to your login page in the `Path to your login page` setting. For example, if your login form is on your homepage enter `/`, if your login form is on the `my-account` page enter `/my-account`.

If you are using a plugin to create your login form, it may be automatically redirecting users after they successfully log in. The problem with this is that we need to be passing the Discourse SSO parameters to WordPress after login. To get around this, we need to hook into whatever filter the plugin has added to their redirect. Here's how to do it with the `Sidebar Login` plugin:

```php
add_filter('sidebar_login_widget_login_redirect', 'my_custom_redirect');
function my_custom_redirect( $redirect ) {
        // If the 'redirect_to' key has been set, we want to use it.
	if ( array_key_exists( 'redirect_to', $_GET ) ) {
		$redirect = $_GET['redirect_to'];
		return $redirect;
	}
	return $redirect;
}
```

###Use the WooCommerce login page

Currently, there is some WooCommerce support build into the plugin. To use the WooCommerce `my-account` page as the login page, all you need to do is enter `/my-account` into the Discourse `Path to your login page` setting.

###Customize any text displayed by the plugin

To override any of the text strings displayed by the plugin, find the exact string that you wish to override and use it to create a function similar to this one in your `functions.php` file:

```php
// This will change the text 'Continue the discussion' to 'Keep this discussion going'
add_filter( 'gettext', 'change_continue_discussion_text', 20, 3 );
function change_continue_discussion_text( $translated_text, $text, $domain ) {
	switch ( $translated_text ) {
		case 'Continue the discussion' :
			$translated_text = __( 'Keep this discussion going', 'wp-discourse' );
			break;
	}

	return $translated_text;
}
```
