You have two options available to translate text, the first is with a plugin such as “Loco Translate”, the second is through adding a custom function to your theme's `functions.php` file.

## `functions.php`

```php
/**
 * Translate text strings
 * @link http://codex.wordpress.org/Plugin_API/Filter_Reference/gettext
 */
add_filter( 'gettext', function( $translated_text, $text, $domain ) {
    return ( $domain == 'site-reviews' && $translated_text == 'Submit your review' )
        ? __( 'Make it so!', 'site-reviews-custom' )
        : $translated_text;
}, 20, 3 );
```
