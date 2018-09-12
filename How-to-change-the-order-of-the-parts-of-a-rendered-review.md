### PLEASE NOTE: This method will only work in Site Reviews v2! Once Site Reviews v3 is released, this method will no longer work. Instead, you will use a custom "review.php" template in your theme as shown in the v3.0 documentation.

Add the following filter hook to your theme's `functions.php` file, then change the order of the `$orderOfParts` array inside this function to suit your needs.

```php
/**
 * Site Reviews: Change the order of the parts of a rendered review
 *
 * @param string $renderedReview
 * @param array $renderedParts
 * @return string
 */
add_filter( 'site-reviews/rendered/review', function( $renderedReview, $renderedParts ) {
    // Change the order of this array to change the order of the review parts 
    $orderOfParts = [
        'title',
        'meta',
        'review',
        'avatar',
        'author',
        'response',
    ];
    $sortedParts = array_replace( array_flip( $orderOfParts ), $renderedParts );
    return sprintf( '<div class="glsr-review">%s</div>',
        array_reduce( $sortedParts, function( $carry, $part ) {
            return $carry.$part;
        })
    );
}, 10, 2 );
```