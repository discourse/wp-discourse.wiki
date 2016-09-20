##WooCommerce support

**Note:** version 1.0.0 of the WP Discourse plugin has removed it's built-in support for the WooCommerce plugin. The reason for doing this is to develop a separate plugin that hooks into WooCommerce function. That plugin can be found here: [WP Discourse WooCommerce Support](https://github.com/scossar/wp-discourse-woocommerce-support).

If you are using WP Discourse for your WooCommerce site, you can either install the plugin, or, for now, add these two functions to your theme's `functions.php` file:

```php
/**
 * Sets the login redirect so that it can include the query parameters required for single sign on with Discourse.
 *
 * @param string $redirect The redirect URL supplied by WooCommerce.
 *
 * @return mixed
 */
function my_namespace_wp_discourse_woocommerce_redirect( $redirect ) {
    if ( isset( $_GET['redirect_to'] ) && esc_url_raw( wp_unslash( $_GET['redirect_to'] ) ) ) { // Input var okay.
        $redirect = esc_url_raw( wp_unslash( $_GET['redirect_to'] ) ); // Input var okay.

        return $redirect;
    }

    return $redirect;
}
add_filter( 'woocommerce_login_redirect', 'my_namespace_wp_discourse_woocommerce_redirect' );
```

```php
/**
 * Replaces the WooCommerce comments count with the Discourse comments count.
 *
 * @param int $count The comments count returned from WooCommerce.
 *
 * @return mixed
 */

function my_namespace_wp_discourse_comments_number( $count ) {
    global $post;
    $discourse_post_id = get_post_meta( $post->ID, 'discourse_post_id', true );

    if ( $discourse_post_id > 0 ) {
        $count = get_post_meta( $post->ID, 'discourse_comments_count', true );

        return $count;
    }

    return $count;
}
add_filter( 'woocommerce_product_review_count', 'my_namespace_wp_discourse_comments_number' );
```

For more details, please see the [WP Discourse WooCommerce Support README](https://github.com/scossar/wp-discourse-woocommerce-support).
