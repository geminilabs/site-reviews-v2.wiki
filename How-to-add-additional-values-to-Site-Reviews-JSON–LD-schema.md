Site Reviews only generates the basic required schema for what is being reviewed, along with the review and rating schema. Depending on what schema type you have set in the Settings (for example "LocalBusiness"), Google's Structured Data Testing Tool may show you warnings of missing recommended (but not required) values.

You have two options to add these additional missing values:

1. Use a third-party JSON-LD schema WordPress plugin.

2. Use the Site Reviews provided filter hooks to modify the schema array before it is printed to the page. You can find the documentation in the "Site Reviews -> Get Help -> Documentation -> Hooks" page.

Here is an example of how to use a filter hook in your theme's functions.php file to add the missing telephone, address, and priceRange values to a LocalBusiness schema: 

```php
/**
 * Adds the address, priceRange, and telephone to a LocalBusiness schema
 */
add_filter( "site-reviews/schema/LocalBusiness", function( $schema ) {
    $schema['address'] = [
        '@type' => 'PostalAddress',
        'streetAddress' => '1 Infinite Loop',
        'addressLocality' => 'Cupertino',
        'addressRegion' => 'CA',
        'postalCode' => '95014',
        'addressCountry' => [
            '@type' => 'Country',
            'name' => 'US',
        ],
    ];
    $schema['priceRange'] = '$$$-$$$$';
    $schema['telephone'] = '+18006927753';
    return $schema;
});
```