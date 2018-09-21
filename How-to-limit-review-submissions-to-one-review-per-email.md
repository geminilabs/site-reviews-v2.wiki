This code snippet should be put into your theme's `functions.php` file.

This code will limit submitted reviews to only one review per email submitted, provided the submission form is set to automatically assign submitted reviews to a page or post.

### This example is for Site Reviews v2.0 (the hook is deprecated in v3.0)

```php
/**
 * Site Reviews v2.0 only!
 * @param bool|string $result
 * @param array $request
 * @return bool|string
 */
add_filter( 'site-reviews/validate/review/submission', function( $result, $request ) {
    if( empty( $request['email'] ) || empty( $request['assign_to'] )) {
        return $result;
    }
    $reviews = get_posts([
        'posts_per_page' => -1,
        'post_type' => 'site-review',
        'meta_query' => [[
            'key' => 'assigned_to',
            'value' => $request['assign_to'],
        ],[
            'key' => 'email',
            'value' => $request['email'],
        ]],
    ]);
    return count( $reviews ) >= 1
        ? __( 'You have already submitted a review.', 'custom-text' )
        : $result;
}, 10, 2 );
```

### This example is for Site Reviews v3.0

```php
/**
 * Site Reviews v3.0
 * @param bool|string $result
 * @param array $request
 * @return bool|string
 */
add_filter( 'site-reviews/validate/custom', function( $result, $request ) {
    if( empty( $request['email'] ) || empty( $request['assign_to'] )) {
        return $result;
    }
    $reviews = get_posts([
        'posts_per_page' => -1,
        'post_type' => 'site-review',
        'meta_query' => [[
            'key' => 'assigned_to',
            'value' => $request['assign_to'],
        ],[
            'key' => 'email',
            'value' => $request['email'],
        ]],
    ]);
    return count( $reviews ) >= 1
        ? __( 'You have already submitted a review.', 'custom-text' )
        : $result;
}, 10, 2 );
```