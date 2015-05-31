In theme files there several action hooks called. You may use theme to execute your functions in appropriate sections. 
###The actions list:
- aus_begin_theme
- aus_before_page
- aus_in_header
- aus_after_header
- aus_before_post
- aus_after_post
- aus_before_loop
- aus_after_loop
- aus_before_right
- aus_after_right
- aus_before_left
- aus_after_left
- aus_before_footer
- aus_after_footer

Exaple of using actions hooks:
```
add_action( 'aus_after_post', 'my_function_after_post_full_view' );

function my_function_after_post_full_view() {
  if ( is_singular() ) {
    echo '<div class="share-buttons">...</div>';
  }
}
```