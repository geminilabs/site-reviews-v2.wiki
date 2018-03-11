```php
/**
 * @param array $reviewValues
 *     author => the reviewer's name
 *     email => the reviewer's email
 *     assigned_to => the post_id of the page the review is assigned to
 *     content => the review text
 *     rating => the review rating (1-5)
 *     title => the review title
 * @param string $reviewCategory The taxonomy ID or slug
 * @return void
 */
function createSiteReview( array $reviewValues, $reviewCategory = '' ) {
    if( !function_exists( 'glsr_resolve' ))return;
    $database = glsr_resolve( 'Database' );
    $user = wp_get_current_user();
    $review = wp_parse_args( $reviewValues, [
        'author' => $user->exists() ? $user->display_name : '',
        'email' => $user->exists() ? $user->user_email : '',
        'assigned_to' => '',
        'content' => '',
        'ip_address' => glsr_resolve( 'Helper' )->getIpAddress(),
        'rating' => '0',
        'review_type' => 'local',
        'title' => '',
    ]);
    $review['avatar'] = get_avatar_url( $review['email'] );
    $command = new GeminiLabs\SiteReviews\Commands\SubmitReview(
        array_fill_keys( ['_wp_http_referer', 'assign_to', 'blacklisted', 'category', 'content', 'email', 'form_id', 'name', 'rating', 'title'], '' )
    );
    $post_id = $database->createReview( $review, $command );
    $database->setReviewMeta( $post_id, $reviewCategory );
}
```
Example usage:

```php
createSiteReview([
    'author' => 'Jane Doe',
    'email' => 'jane@doe.com',
    'content' => 'This is my review.',
    'rating' => '5',
    'title' => 'Amazing Service!',
]);
```
