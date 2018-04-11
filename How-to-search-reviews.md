Add this function to your theme's functions.php file.

You can now go to a page that displays your reviews and search for specific reviews like this: 

https://example.com/reviews/?search-reviews=findme

```php
/**
 * Change the Site Review WP_Query if a search is being made
 * Example: https://example.com/reviews/?search-reviews=findme
 * @return void
 */
add_action( 'pre_get_posts', function( &$query ) {
    if( $query->query_vars['post_type'] != 'site-review' )return;
    if( $searchQuery = filter_input( INPUT_GET, 'search-reviews' )) {
        $query->query_vars['s'] = $searchQuery;
    }
});
```