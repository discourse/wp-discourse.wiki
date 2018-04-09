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