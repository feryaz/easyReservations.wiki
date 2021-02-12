If you are using custom easyReservations template overrides in your theme you need to declare easyReservations support using the add_theme_support function. easyReservations template overrides are only enabled on themes that declare easyReservations support. If you do not declare easyReservations support in your theme, easyReservations will assume the theme is not designed for easyReservations compatibility and will use shortcode-based unsupported theme rendering to display the catalog.

Declaring easyReservations support is straightforward and involves adding one function in your theme's functions.php file.

Basic usage:
> function mytheme_add_easyreservations_support() {
> 	add_theme_support( 'easyreservations' );
> }
> add_action( 'after_setup_theme', 'mytheme_add_easyreservations_support' );

Make sure you are using the after_setup_theme hook and not the init hook. Read more about this at the documentation for add_theme_support.

Usage with settings:
> function mytheme_add_easyreservations_support() {
> 	add_theme_support( 'easyreservations', array(
> 		'thumbnail_image_width' => 150,
> 		'single_image_width'    => 300,

>         'resource_grid'          => array(
>             'default_rows'    => 3,
>             'min_rows'        => 2,
>             'max_rows'        => 8,
>             'default_columns' => 4,
>             'min_columns'     => 2,
>             'max_columns'     => 5,
>         ),
> 	) );
> }
> add_action( 'after_setup_theme', 'mytheme_add_easyreservations_support' );
These are optional theme settings that you can set when declaring easyReservations support.

thumbnail_image_width and single_image_width will set the image sizes for the catalog. If these are not declared when adding theme support, the user can set image sizes in the Customizer under the easyReservations > Resource Images section. 

The 'product_grid' settings let theme developers set default, minimum, and maximum column and row settings for the Shop. Users can set the rows and columns in the Customizer under the easyReservations > Product Catalog section. 

