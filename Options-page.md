# Options API

You can easily add custom option fields using wordpress standart add_settings_field() function.
You can check some examples below:

To insert image upload button:
```
add_settings_field(
	'logo_img',
	'<label for="logo_img">' . __( 'Logo Image', 'aus-basic' ) . '</label>',
	array( $this, 'input'),
	$this->theme_slug . '_theme_options',
	$this->theme_slug . '_theme_settings_section',
	array(
		'id' => 'logo_img',
		'type' => 'image',
		'description' => __( 'Insert image url or upload', 'aus-basic' ),
	)
);
```
To insert thumnails select menu:
```
add_settings_field(
	'thumbnail_img',
	'<label for="thumbnail_img">' . __( 'Default thumbnail', 'aus-basic' ) . '</label>',
	array( $this, 'input'),
	$this->theme_slug . '_theme_options',
	$this->theme_slug . '_theme_settings_section',
	array(
		'id' => 'thumbnail_img',
		'type' => 'image',
		'description' => __( 'Insert image url or upload', 'aus-basic' ),
	)
);
```
To insert custom select field:
```
add_settings_field(
	'show_sidebar',
	'<label for="thumbnail_img">' . __( 'Show sidebar', 'themeslug' ) . '</label>',
	array( $this, 'input'),
	$this->theme_slug . '_theme_options',
	$this->theme_slug . '_theme_settings_section',
	array(
		'id' => 'show_sidebar',
		'type' => 'select',
		'description' => __( 'Show sidebar description', 'themeslug' ),
		'options' => array( 'on' => 'Yes', 'off' => 'No'),
	)
);
```