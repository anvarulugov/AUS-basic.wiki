### Options API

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
		'atts' => array( 'style' => 'width:auto;')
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
To insert radio buttons list:
```
add_settings_field(
	'show_logo',
	__( 'Show logo', 'themeslug' ),
	array( $this, 'input'),
	$this->theme_slug . '_theme_options',
	$this->theme_slug . '_theme_settings_section',
	array(
		'id' => 'show_logo',
		'type' => 'radio',
		'description' => __( 'Show logo description', 'themeslug' ),
		'options' => array( 'on' => 'Yes', 'off' => 'No'),
	)
);
```
Supported field types:
- radio - radio buttons list
- textarea - wordpress visual editor
- select - simple custom select field
- categories (alias: cats) - lists wordpress categories
- thumbnails - lists wordpress standart and custom image sizes in select field
- image - image upload field
- checkbox - check box field
- email - simple email field
- text - simple text field