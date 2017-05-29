The html templates used for publishing posts on Discourse and for displaying comments on WordPress can be customized in your theme. This is done by hooking into the filters that are applied to each template.

### The available filters and their associated html

#### discourse_replies_html
The `discourse_replies_html` filter is applied to the html that wraps around the entire comments section. The default html for this section is:
```html
<div id="comments" class="comments-area">
    <h2 class="comments-title discourse-comments-title"><?php esc_html( self::get_text_options( 'notable-replies-text' ) ); ?></h2>
    <ol class="comment-list">{comments}</ol>
    <div class="respond comment-respond">
	<h3 id="reply-title" class="comment-reply-title">
	    <?php esc_html( self::get_text_options( 'continue-discussion-text' ) . ' ' ); ?>
	    <a href="{topic_url}">
	        {discourse_url_name}
	    </a>
        </h3>
        <p class="more-replies">{more_replies}</p>
	<div class="comment-reply-title">
	    <h4 class="discourse-participants"><?php esc_html( self::get_text_options( 'participants-text' ) ); ?></h4>
	    <p>{participants}</p>
	</div>
    </div><!-- #respond -->
</div>
```

The tags available for you to use in this template are: `{comments}`, `{discourse_url}`, `{discourse_url_name}`, `{topic_url}`, `{more_replies}`, `{participants}`.

To customize the replies_html, add a function similar to the following to your theme's `functions.php` file.

*Note:* the `self::get_text_options()` function is not available in your custom template.

```php
function custom_discourse_replies( $input ) {
	ob_start();
	?>

        <!-- add your customization here -->

    <?php
	$output = ob_get_clean();
	return $output;
}
add_filter( 'discourse_replies_html', 'custom_discourse_replies' );
```

#### discourse_no_replies

The `discourse_no_replies_html` filter is applied to the html that is returned when there are no replies to the post.

The default html for this section is:
```html
<div id="comments" class="comments-area">
    <div class="respond comment-respond">
        <h3 id="reply-title" class="comment-reply-title">
            <?php esc_html( self::get_text_options( 'start-discussion-text' ) . ' ' ); ?>
            <a href="{topic_url}">
		{discourse_url_name}
            </a></h3>
    </div><!-- #respond -->
</div>
```

The tags available for you to use in this template are: `{comments}`, `{discourse_url}`, `{discourse_url_name}`, `{topic_url}`.

To customize the no_replies_html, add a function similar to the following to your theme's `functions.php` file.

*Note:* the `self::get_text_options()` function is not available in your custom template.

```php
function custom_discourse_no_replies( $input ) {
	ob_start();
	?>
       
        <!-- Add your code here. This example wraps the template in the `.my-wrapper` div -->
        <div class="my-wrapper">
        <?php echo $input; ?>
        </div><!-- /.my-wrapper -->

    <?php
	$output = ob_get_clean();
	return $output;
}
add_filter( 'discourse_no_replies_html', 'custom_discourse_no_replies' );
```

#### discourse_comment_html

The `discourse_comment_html` filter is applied to the html that is used to display individual comments on the WordPress site.

The default html for this section is:

```html
<li class="comment even thread-even depth-1">
    <article class="comment-body">
        <footer class="comment-meta">
            <div class="comment-author vcard">
                <img alt="" src="{avatar_url}" class="avatar avatar-64 photo avatar-default"
                     height="64"
                     width="64">
                <b class="fn"><a href="{topic_url}" rel="external"
                                 class="url">{
                        username}</a></b>
                <span class="says"> says:</span><! -- screen reader text -->
            </div>
            <! -- .comment - author -->
            <div class="comment-metadata">
                <time pubdate="" datetime="{comment_created_at}">{
                    comment_created_at}
                </time>
            </div>
            <! -- .comment - metadata -->
        </footer>
        <! -- .comment - meta -->
        <div class="comment-content">{
            comment_body}
        </div>
        <! -- .comment - content -->
    </article>
    <! -- .comment - body -->
</li>
 
```

The tags available to use in this tempalte are: `{avatar_url}`, `{user_url}`, `{username}`, `{fullname}`, `{comment_body}`, `{comment_created_at}`, `{comment_url}`.

To customize the comment_html, add a function similar to this to your theme's `functions.php` file.

*Note:* the `self::get_text_options()` function is not available in your custom template.

```php
function custom_discourse_comment( $input ) {
	ob_start();
	?>
        
        <!-- Add your code here. This example changes the avatar height to 32px. -->
        <li class="comment even thread-even depth-1">
      <article class="comment-body">
        <footer class="comment-meta">
          <div class="comment-author vcard">
            <img alt="" src="{avatar_url}" class="avatar avatar-64 photo avatar-default" height="32" width="32">
            <b class="fn"><a href="{topic_url}" rel="external" class="url">{fullname}</a></b>
            <span class="says">says:</span>
          </div>
          <!-- .comment-author -->
          <div class="comment-metadata">
            <time pubdate="" datetime="{comment_created_at}">{comment_created_at}</time>
          </div>
          <!-- .comment-metadata -->
        </footer>
        <!-- .comment-meta -->
        <div class="comment-content">{comment_body}</div>
        <!-- .comment-content -->
      </article>
      <!-- .comment-body -->
    </li>

    <?php
	$output = ob_get_clean();
	return $output;
}
add_filter( 'discourse_comment_html', 'custom_discourse_comment' );
```

#### discourse_publish_format_html

The `discourse_publish_format_html` filter is applied to the html that is used to display the WordPress post on the Discourse site.

The default html for this section is:

```html
<small><?php esc_html( self::get_text_options( 'published-at-text' ) ); ?>
    {blogurl}
</small><br>{excerpt}
```

The tags available to use in this template are: `{excerpt}`, `{blogurl}`, `{author}`, `{thumbnail}`, `{featuredimage}`.

To customize the publish_format_html, add a function similar to this to your theme's `functions.php` file.

*Note:* the `self::get_text_options()` function is not available in your custom template.

```php
function discourse_publish_format( $input ) {
	ob_start();
	?>

        <!-- Add your code here. This example changes the original `<small>` tags to `<strong>` -->
	<strong>Originally published at: {blogurl}</strong><br>{excerpt}

    <?php
	$output = ob_get_clean();
	return $output;
}
add_filter( 'discourse_publish_format_html', 'discourse_publish_format' );
```

#### discourse_participant_html

The `discourse_participant_html` filter is applied to the html that displays information about who has commented on a post.

The default html for this section is:
```html
<img alt="" src="{avatar_url}" class="avatar avatar-25 photo avatar-default" height="25" width="25">
```

The tags available to use in this template are: `{discourse_url}`, `{discourse_url_name}`, `{topic_url}`, `{avatar_url}`, `{user_url}`, `{username}`

To customize the participant_html, add a function similar to this to your theme's `functions.php` file:

```php
function custom_discourse_participant( $input ) {
	ob_start();
	?>
        
        <!-- Add your code here. This example adds the username before each avatar. -->
	{username} <?php echo $input; ?>

    <?php
	$output = ob_get_clean();
	return $output;
}
add_filter( 'discourse_participant_html', 'custom_discourse_participant' );
```
