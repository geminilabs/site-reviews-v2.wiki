Add this to your active theme's functions.php file:

**For Site Reviews v2 only:**
```php
/**
 * Use this if you are using Site Review v2
 *
 * Prefix the page/post excerpt with the Site Reviews rating summary 
 * @param string $excerpt
 * @param \WP_Post $post
 * @return string
 */
add_filter( 'get_the_excerpt', function( $excerpt, $post ) {
    if( in_array( $post->post_type, ['page','post'] )) {
        $excerpt = do_shortcode( '[site_reviews_summary assigned_to=post_id hide=bars,summary show_if_empty=false]' ).$excerpt;
    }
    return $excerpt;
}, 10, 2 );
```

**For Site Reviews v3.0 only:**

```php
/**
 * Use this if you are using Site Review v3.0
 *
 * Prefix the page/post excerpt with the Site Reviews rating summary 
 * @param string $excerpt
 * @param \WP_Post $post
 * @return string
 */
add_filter( 'get_the_excerpt', function( $excerpt, $post ) {
    if( in_array( $post->post_type, ['page','post'] )) {
        $excerpt = do_shortcode( '[site_reviews_summary assigned_to=post_id hide=bars,summary,if_empty]' ).$excerpt;
    }
    return $excerpt;
}, 10, 2 );
```