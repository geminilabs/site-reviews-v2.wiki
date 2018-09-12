Please note: If you have the "Require Approval" setting enabled in the Site Review settings, any review created manually will automatically be created with a unapproved/pending status.

### These instructions are for Site Reviews v2:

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
function create_site_review_version_2( array $reviewValues, $reviewCategory = '' ) {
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
    $post_id = $database->createReview( $review, (object)['blacklisted' => false] );
    $database->setReviewMeta( $post_id, $reviewCategory );
}
```
Example usage:

```php
$reviewData = [
    'author' => 'Jane Doe',
    'content' => 'This is my review.',
    'date' => gmdate( 'Y-m-d H:i:s', strtotime( '01-06-2013' )),
    'email' => 'jane@doe.com',
    'rating' => '5',
    'title' => 'Amazing Service!',
];
$reviewCategoryId = 13; // can also be a slug
create_site_review_version_2( $reviewData, $reviewCategoryId );
```

### These instructions are for Site Reviews v3.0:

```php
/**
 * @param array $reviewValues
 *     assign_to => the post_id of the page to assign the review to
 *     category => comma-seperated list of Site Reviews category IDs or slugs
 *     content => the review text
 *     date => the review date: Y-m-d H:i:s
 *     email => the reviewer's email
 *     ip_address => the IP address of the reviewer
 *     name => the reviewer's name
 *     rating => the review rating (1-5)
 *     title => the review title
 * @return false|GeminiLabs\SiteReviews\Review
 */
function create_site_review_version_3( array $reviewValues ) {
    if( !function_exists( 'glsr' ))return;
    $user = wp_get_current_user();
    $review = wp_parse_args( $reviewValues, [
        'assign_to' => '',
        'category' => '',
        'content' => '',
        'email' => $user->exists() ? $user->user_email : '',
        'name' => $user->exists() ? $user->display_name : '',
        'rating' => '',
        'title' => '',
    ]);
    return glsr( 'Database\ReviewManager' )->create(
        new GeminiLabs\SiteReviews\Commands\CreateReview( $review );
    );
}
```

Example usage:

```php
$review = create_site_review_version_3([
    'name' => 'Jane Doe',
    'content' => 'This is my review.',
    'date' => gmdate( 'Y-m-d H:i:s', strtotime( '01-06-2013' )),
    'email' => 'jane@doe.com',
    'rating' => 5,
    'title' => 'Amazing Service!',
]);
```
