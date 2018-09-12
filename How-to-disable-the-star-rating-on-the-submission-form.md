### PLEASE NOTE: These instructions are only for Site Reviews v2! Once Site Reviews v3 is released, this method will no longer be needed as you will be able to un-require the rating field from the settings, and hide the rating field with the widget/shortcode.

The star-rating in Site Reviews is central to the functionality of the plugin which is why is is required. It determines the overall score, the reviews that are shown, and the meta schema for search engines.

However, if disabling the star-rating is absolutely necessary, this page explains how to do it.

### Step 1

Add the following filter hook to your theme's `functions.php` file. This will disable the star-rating validation rule.

```php
/**
 * Disable the star-rating requirement of Site Reviews
 *
 * @return array
 */
add_filter( 'site-reviews/validation/rules', function( $rules ) {
    unset( $rules['rating'] );
    return $rules;
});
```

### Step 2

You also will need to add a custom submission form template file to your theme which will override the one used by Site Reviews. Once you have added this file to your theme, you will need to edit it and __REMOVE__ the rating field.

To learn how to add this file to your theme correctly, please read the following link: [Custom Submission Form Field Order](https://github.com/geminilabs/site-reviews/wiki/Custom-Submission-Form-Field-Order)

### Step 3

Now that you have removed both the star-rating requirement and the star-rating field from your submission form, you will need to edit your shortcode options.

By default the `[site_reviews]` shortcode displays all reviews with a minimum 1-star rating. Because you have have disabled the star-rating functionality, all reviews submitted will now have a rating of 0-star. To display these 0-star ratings, you will need to write the shortcode like this:

```
[site_reviews rating=0]
```

### Caveats

If you disable the star-rating, all reviews will have a rating of 0-stars which will make the `[site_reviews_summary]` shortcode useless because it depends on the review ratings to calculate the score. Additionally, the ld+json review schema will no longer contain the rating values.