Post type creator wraps the WordPress function `register_post_type()` and add some custom options and makes the interface easier. There are only two required fields to get full functionality with the optimised defaults.


```php
$options = array(
  // Use ACF for storing meta data
  'use_acf' => true
);

$ptc = new PE_Post_Type_Creator();
$text_domain = 'text-domain';
        
$ptc->set_post_types(array(
    'stores' => array(
        'singular_label' => _x('store', 'Post type plural', $text_domain),
        'plural_label'  => _x('stores', 'Post type singular', $text_domain)
    )
));

add_action( 'init', array($ptc, 'init'), 0 );
```

Full usage:

```php
$ptc = new Post_Type_Creator();
$text_domain = 'text-domain';
        
$ptc->set_post_types(array(
    'stores' => array(
        'singular_label' => _x('store', 'Post type plural', $text_domain),
        'plural_label'  => _x('stores', 'Post type singular', $text_domain),
        'description'   => _x('All company stores', 'Post type description', $text_domain),
        
        // Make post type drag and drop sortable in admin list view (default: false)
        'sortable'      => true,

        //Custom post statuses
        'post_statuses' => array(
            // 'slug' => array($args_array)
            // https://codex.wordpress.org/Function_Reference/register_post_status
            'active'   => array(
                'singular_label'            => _x('Active', 'Post status singular', $text_domain),
                'plural_label'              => _x('Active', 'Post status plural', $text_domain),
                'public'                    => true,
                'show_in_admin_status_list' => true
            ),
            'completed'   => array(
                'singular_label'            => _x('Completed', 'Post status singular', $text_domain),
                'plural_label'              => _x('Completed', 'Post status plural', $text_domain),
                'public'                    => true,
                'show_in_admin_status_list' => true
            ),
        ),
        'admin_columns' => array(
            'image' => array(
                //Column header/label
                'label' => 'Image',
                //In what position should the column be (optional)
                'location'  => 2,
                //callback for column content. Arguments: $post_id
                'cb'    => 'example_get_featured_image_column' 
            )
        )
        
        // Override any defaults from register_post_type()
        // http://codex.wordpress.org/Function_Reference/register_post_type
        'supports'            => array( 'title', 'editor', 'thumbnail',),
        'taxonomies'          => array( 'area' ),
    )
));

add_action( 'init', array($ptc, 'init'), 0 );

function example_get_featured_image_column( $post_id )
{
    echo get_the_post_thumbnail( $post_id, 'thumbnail' );
}