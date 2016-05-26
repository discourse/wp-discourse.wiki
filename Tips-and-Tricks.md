###Use a custom login page

The default WordPress login page is found at `wp-login.php`. To use a custom login page when SSO is enabled, enter the path to your login page in the `Path to your login page` setting. For example, if your login form is on your homepage enter `/`, if your login form is on the `my-account` page enter `/my-account`.

If you are using a plugin to create your login form, it may be automatically redirecting users after they successfully log in. The problem with this is that we need to be passing the Discourse SSO parameters to WordPress after login. To get around this, we need to hook into whatever filter the plugin has added to their redirect. Here's how to do it with the `Sidebar Login` plugin:

```php
add_filter('sidebar_login_widget_login_redirect', 'my_custom_redirect');
function my_custom_redirect( $redirect ) {
	if ( array_key_exists( 'redirect_to', $_GET ) ) {
		$redirect = $_GET['redirect_to'];
		return $redirect;
	}
	return $redirect;
}
```

