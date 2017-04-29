### 1. Add the following code to your theme's `functions.php` file
```php
/**
 * This hook replaces the submission form with a custom one in your theme directory.
 * @return string
 */
add_filter( 'site-reviews/addon/views/file', function( $file, $view ) {
    $customFile = sprintf( '%s/site-reviews/submit-form.php', get_stylesheet_directory() );
    if( $view == 'submit/index' && file_exists( $customFile )) {
        return $customFile;
    }
    return $file;
}, 10, 2 );
```

### 2. Save the following code to a new file in your theme directory located at: `{YOUR_THEME_DIRECTORY}/site-reviews/submit-form.php`

For example, if you are using the official WordPress Twenty Seventeen theme, you should create the file in the following path: `/wp-content/themes/twentyseventeen/site-reviews/submit-form.php`

```php
<?php defined( 'WPINC' ) || die; ?>

<form method="post" action="" name="glsr-<?= $form_id; ?>" class="<?= $class; ?>">
<?php

    /**
     * ---------------------------------------------------------------------------------------------
     * You can re-order the following fields to change the order they are displayed
     */

    // Name field
    $html->renderField([
        'type' => 'text',
        'name' => 'name',
        'errors' => $errors,
        'label' => $db->getOption( 'settings.reviews-form.name.label' ),
        'placeholder' => $db->getOption( 'settings.reviews-form.name.placeholder' ),
        'prefix' => false,
        'render' => !in_array( 'name', $exclude ),
        'required' => true,
        'suffix' => $form_id,
        'value' => $values['name'],
    ]);

    // Email field
    $html->renderField([
        'type' => 'email',
        'name' => 'email',
        'errors' => $errors,
        'label' => $db->getOption( 'settings.reviews-form.email.label' ),
        'placeholder' => $db->getOption( 'settings.reviews-form.email.placeholder' ),
        'prefix' => false,
        'render' => !in_array( 'email', $exclude ),
        'required' => true,
        'suffix' => $form_id,
        'value' => $values['email'],
    ]);

    // Title field
    $html->renderField([
        'type' => 'text',
        'name' => 'title',
        'errors' => $errors,
        'label' => $db->getOption( 'settings.reviews-form.title.label' ),
        'placeholder' => $db->getOption( 'settings.reviews-form.title.placeholder' ),
        'prefix' => false,
        'render' => !in_array( 'title', $exclude ),
        'required' => true,
        'suffix' => $form_id,
        'value' => $values['title'],
    ]);

    // Review field
    $html->renderField([
        'type' => 'textarea',
        'name' => 'content',
        'errors' => $errors,
        'label' => $db->getOption( 'settings.reviews-form.content.label' ),
        'placeholder' => $db->getOption( 'settings.reviews-form.content.placeholder' ),
        'prefix' => false,
        'rows' => 5,
        'render' => !in_array( 'content', $exclude ),
        'required' => true,
        'suffix' => $form_id,
        'value' => $values['content'],
    ]);

    // Rating field
    $html->renderField([
        'type' => 'select',
        'name' => 'rating',
        'class' => 'glsr-star-rating',
        'errors' => $errors,
        'label' => $db->getOption( 'settings.reviews-form.rating.label' ),
        'prefix' => false,
        'render' => !in_array( 'rating', $exclude ),
        'suffix' => $form_id,
        'value' => $values['rating'],
        'options' => [
            ''  => __( 'Select a Rating', 'site-reviews' ),
            '5' => __( 'Excellent', 'site-reviews' ),
            '4' => __( 'Very Good', 'site-reviews' ),
            '3' => __( 'Average', 'site-reviews' ),
            '2' => __( 'Poor', 'site-reviews' ),
            '1' => __( 'Terrible', 'site-reviews' ),
        ],
    ]);

    // Terms field
    $html->renderField([
        'type' => 'checkbox',
        'name' => 'terms',
        'errors' => $errors,
        'options' => $db->getOption( 'settings.reviews-form.terms.label' ),
        'prefix' => false,
        'render' => !in_array( 'terms', $exclude ),
        'required' => true,
        'suffix' => $form_id,
        'value' => $values['terms'],
    ]);

    /**
     * End of fields that can be re-ordered
     * ---------------------------------------------------------------------------------------------
     */

    $html->renderField([
        'type' => 'hidden',
        'name' => 'action',
        'prefix' => false,
        'value' => 'post-review',
    ]);

    $html->renderField([
        'type' => 'hidden',
        'name' => 'form_id',
        'prefix' => false,
        'value' => $form_id,
    ]);

    $html->renderField([
        'type' => 'hidden',
        'name' => 'assign_to',
        'prefix' => false,
        'value' => $assign_to,
    ]);

    $html->renderField([
        'type' => 'hidden',
        'name' => 'category',
        'prefix' => false,
        'value' => $category,
    ]);

    $html->renderField([
        'type' => 'hidden',
        'name' => 'excluded',
        'prefix' => false,
        'value' => esc_attr( json_encode( $exclude )),
    ]);

    wp_nonce_field( 'post-review' );

    if( $message ) {
        printf( '<div class="glsr-form-messages%s">%s</div>', ( $errors ? ' gslr-has-errors' : '' ), $message );
    }

    $html->renderField([
        'type' => 'submit',
        'prefix' => false,
        'value' => __( 'Submit your review', 'site-reviews' ),
    ]);

?>
</form>
```