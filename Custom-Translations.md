You have two options available to translate text, the first is through adding a custom function to your theme's `functions.php` file, the second is with a plugin such as [Loco Translate](https://wordpress.org/plugins/loco-translate/).

### Option 1: functions.php

The following snippet changes the "Submit your review" button text: 

```php
/**
 * Translate text strings
 *
 * @link http://codex.wordpress.org/Plugin_API/Filter_Reference/gettext
 */
add_filter( 'gettext', function( $translated_text, $text, $domain ) {

    $translations = [
        'Submit your review' => __( 'Make it so!', 'site-reviews-custom' ),
        // add any other custom translations here ...
    ];

    return ( $domain == 'site-reviews' && array_key_exists( $translated_text, $translations ))
        ? $translations[$translated_text]
        : $translated_text;
}, 20, 3 );
```

### Option 2: [Loco Translate](https://wordpress.org/plugins/loco-translate/) plugin

1. The first thing to do it determine your “Site Language”. In the screenshot below, you can see that my site language is “English (United States)”.

![screenshot](https://cloud.githubusercontent.com/assets/134939/24510270/bc038482-1536-11e7-9ec4-a8e666de8e43.png)

2. Next, go to the “Loco Translate” page for the Site Reviews plugin and click, “New language”.

![screenshot](https://cloud.githubusercontent.com/assets/134939/24510396/16911284-1537-11e7-9149-d8b85d0c2694.png)

3. Make sure to choose the same language as the one set in your WordPress settings (as shown in step 1). Next, choose the “System" location for your new translation and click “Start translating”.

![screenshot](https://cloud.githubusercontent.com/assets/134939/24510447/4010be84-1537-11e7-8b30-7a53e9134b17.png)