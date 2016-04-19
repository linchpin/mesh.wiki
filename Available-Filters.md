### mesh_content_css
Add your own custom CSS to columns/blocks within the post content editor

`apply_filters( 'mesh_content_css', get_stylesheet_directory_uri() . '/css/admin-editor.css' , 'editor_path' ),`

### mesh_section_templates
Filter the selectable layout templates within Mesh

`apply_filters( 'mesh_section_templates', $section_templates );`

#### example: remove a template

```php
add_filter( 'mesh_section_templates', 'hatch_mesh_section_templates', 10, 1 );

function hatch_mesh_section_templates( $section_templates = array() ) {
    unset( $section_templates[0] ); // remove the first element in our sections array and return

    return $section_templates;
}
```
### mesh_tabs
Add custom tabs to the Mesh settings areas.``

`apply_filters( 'mesh_tabs', $tabs );`

### mesh_css_mode
Allow filtering of available css_mode options.

`apply_filters( 'mesh_css_mode', $css_mode );`

#### example: Add a custom option for css framework

If you are familiar with [wp_enqueue_style](https://developer.wordpress.org/reference/functions/wp_enqueue_style/) you can simply select "Disable Mesh CSS" and enqueue your own styles to accomplish the same thing.

Please note that this is only part of a larger example. There will be a larger example to enqueue the proper css as well. 

```php

/* Defaults
$css_mode = array(
    array( 'label' => __( 'Use Mesh CSS', 'linchpin-mesh' ), 'value' => '' ),
    array( 'label' => __( 'Disable Mesh CSS', 'linchpin-mesh' ), 'value' => 0 ),
    array( 'label' => __( 'Use Foundation w/ my theme', 'linchpin-mesh' ), 'value' => 1 ),
    array( 'label' => __( 'Use Bootstrap (coming soon)', 'linchpin-mesh' ), 'value' => 2 ),
);
*/

add_filter( 'mesh_css_mode', 'hatch_mesh_css_mode', 10, 1 );

function hatch_mesh_css_mode( $css_modes ) {
    $css_modes[] = array( 'label' => __( 'My Custom CSS Framework', 'hatch' ), 'value' => (int) 1000 ),
}
```

### mesh_allowed_html
Allow filtering of the approved html within tinymce.

`apply_filters( 'mesh_allowed_html', array_merge_recursive( $post_allowed, $mesh_allowed );` Filter allowed HTML within MCS

### mesh_admin_pointers-
Allow filtering of the available help pointers within the WordPress dashboard.

`apply_filters( 'mesh_admin_pointers-' . $screen_id, array() );`