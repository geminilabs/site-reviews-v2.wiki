Add this to your active theme's functions.php file:

```php
/**
 * Prefix the page/post excerpt with the Site Reviews rating summary 
 * @param string $excerpt
 * @param \WP_Post $post
 * @return string
 */
add_filter( 'get_the_excerpt', function( $excerpt, $post ) {
    if( in_array( $post->post_type, ['page','post'] )) {
        $excerpt = do_shortcode( '[site_reviews_summary assigned_to=post_id hide=bars,summary,if_empty show_if_empty=false]' ).$excerpt;
    }
    return $excerpt;
}, 10, 2 );
```