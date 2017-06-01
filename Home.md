# Using shortcodes in menus

By default, WordPress menu items do not support merge tags. The following filter, added to your theme's `functions.php` file, adds support for shortcodes in menu items.

```php
<?php

//...

add_filter( 'wp_nav_menu', 'my_menu_shortcodes' );
function my_menu_shortcodes( $menu ){
    return do_shortcode( $menu );
}
```