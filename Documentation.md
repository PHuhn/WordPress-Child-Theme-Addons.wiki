# Documentation for WordPress-Child-Theme-Addons

This is a template for a WordPress child theme with a few custom addons.

The addons are as follows:
- gc_get_season (PHP function)
- [gc-fade animation](#gc-fade) (js and CSS)
- [gc_counter animation](#gc_counter) (shortcode, js and CSS)
- [gc_marquee animation](#gc_marquee) (shortcode, js and CSS)
- [gc_type_writer animation](#gc_type_writer) (shortcode, js and CSS)
- [gc_slider animation](#gc_slider) (shortcode, js and CSS)
- [gc_image_item animation](#gc_image_item) (shortcode, js and CSS)
- [gc_slider and gc_image_item](#gc_slider-gc_image_item) example
- [gc_slider_item animation](#gc_slider_item) (shortcode, js and CSS)
- [gc_slider - hand crafted content](#gc_slider-hand-crafted)
- [gc_box_posts](#gc_box_posts) (shortcode and CSS)
- [gc_posts_slider animation](#gc_posts_slider) (shortcode, js and CSS)
- [gc_year](#gc_year) (shortcode)
- [GC Mega-Menu .gc-is-mega-sub-menu Documentation](https://github.com/PHuhn/WordPress-Child-Theme-Addons/wiki/Mega-Menu-Documentation)

## gc_get_season

gc_get_season is a PHP function that returns the following possible string values:
- spring
- summer
- autumn
- winter

One use is that this function can be used to inject a season into the page's class.  For example, say in twenty-twenty theme copy header.php into child theme and change the following from:

`<body <?php body_class(); ?>>`

to:

`<body <?php body_class(gc_get_season( )); ?>>`

The above will render as follows:

`<body class="page-template-default page page-id-667 ... winter ...">`

The following is an example of setting seasonal CSS:

```
/*
**	Seasonal colors
**	body class needs to have a season applied.
*/
body.winter { background-color: white; }
body.spring { background-color: #ffffe6; /* yellowish */ }
body.summer { background-color: #ccffcc; /* greenish */ }
body.fall   { background-color: #fff2e6; /* orangish */ }

body.winter > #site-footer {
	background-image: url("https://www.w3schools.com/w3css/img_snowtops.jpg");
	background-position: 0 -100px;
	opacity: 0.8;
	background-color: lightgray;
}
body.winter > div.header-footer-group { background-color: gray; }

body.spring > #site-footer {
	background-image: url("https://images2.minutemediacdn.com/image/upload/c_crop,h_1196,w_2121,x_0,y_218/f_auto,q_auto,w_1100/v1554930708/shape/mentalfloss/55573-istock-891978706.jpg");
	background-position: 0 -200px;
	opacity: 1;
	background-color: #ffff99;
}
body.spring > div.header-footer-group { background-color: #ffff99; }

body.summer > #site-footer {
	background-image: url("https://www.zastavki.com/pictures/originals/2014/Nature___Seasons___Summer_Waiting_for_the_summer_rain_078345_.jpg");
	background-position: 0 -600px;
	opacity: 0.8;
	background-color: #99ff99;
}
body.summer > div.header-footer-group { background-color: #99ff99; }

body.fall   > .cover-color-overlay,
body.fall   > #site-footer {
	background-image: url("https://wallpapertag.com/wallpaper/full/d/d/0/845916-popular-seasonal-desktop-backgrounds-2560x1440-for-iphone.jpg");
	background-position: 0 -200px;
	opacity: 1;
	background-color: orange;
}
body.fall   > div.header-footer-group { background-color: orangered; }
/* */
```

## <div name='gc-fade'>gc-fade animation</div>

gc-fade animation is a combination of JavaScript and CSS.

This has two CSS classes that defines how often animation occurs as the content come into view as follows:
- **gc-show-on-scroll** (every time the content comes into view)
- **gc-show-once-on-scroll** (only first time when the content comes into view)

This has five CSS classes that animate the content as follows:
- **gc-fade-in** (fade into view)
- **gc-fade-up** (fade from below and transition up into position)
- **gc-fade-down** (fade from above and transition down into position)
- **gc-fade-right** (fade from left and transition right into position)
- **gc-fade-left** (fade from right and transition left into position)

The up/down/right/left transitions also fade-into view.

Each usage requires adding two CSS classes to the block:
- gc-show-on-scroll gc-fade-in
- gc-show-on-scroll gc-fade-up
- gc-show-on-scroll gc-fade-down
- gc-show-on-scroll gc-fade-right
- gc-show-on-scroll gc-fade-left
- gc-show-on-scroll gc-fadeInLeft
- gc-show-on-scroll gc-fadeInLeftBig
- gc-show-on-scroll gc-fadeInRight
- gc-show-on-scroll gc-fadeInRightBig
- gc-show-once-on-scroll gc-fade-in
- gc-show-once-on-scroll gc-fade-up
- gc-show-once-on-scroll gc-fade-down
- gc-show-once-on-scroll gc-fade-right
- gc-show-once-on-scroll gc-fade-left
- gc-show-once-on-scroll gc-fadeInLeft
- gc-show-once-on-scroll gc-fadeInLeftBig
- gc-show-once-on-scroll gc-fadeInRight
- gc-show-once-on-scroll gc-fadeInRightBig


Additional stand-alone animation:
- gc-pulse

This is an example of some HTML with gc-fade styling:

`<p class="has-text-align-center gc-show-on-scroll gc-fade-up"><strong>Fade up</strong></p>`


## <div name='gc_counter'>gc_counter animation</div>

gc_counter animation is a combination of PHP (shortcode), Javascript and CSS.  The gc_counter shortcode only creates the spinning counter.  The gc_counter shortcode does not involve the database.

The following is an example of the shortcode:

`[gc_counter id="cups-1" start="1000" end="2000" inc="50" interval="80"]`

The arguments are as follows:
- id:    (not require) will assign a div id
- start: (defaults to 0) is the starting counter value
- end:   (defaults to 100) is the ending counter value
- inc:   (defaults to 5, not less than 1) is the incremental value of the counter
- interval:  (defaults to 100) is the number of milliseconds between increments

The above example of shortcode is rendered as follows:

`<div class="gc-counter" id="cups-1" data-start="1000" data-end="2000" data-inc="50" data-interval="80">2000</div>`

As the div comes into view, the data attributes are read and then recursively calls the JavaScript setTimeout function.  The gc_counter shortcode will fail if **start** is greater than **end**, **inc** less than 1, **int** less than 10 or **int** greater than 999 (interval less than 100th of a second or one second and larger than a second).

## <div name='gc_marquee'>gc_marquee animation</div>

gc_marquee animation is a combination of PHP (shortcode), Javascript and CSS.  gc_marquee displays a marquee/ticker.

The following is an example of the shortcode:

`[gc_marquee id="marq-1" text="Short marquee text!" milli-sec="10000" height="80" bg-color="black" text-color="#dddddd" text-tag="h3" margin="15" weight="bold"]`

The arguments are as follows:
- id:         (not require) will assign a div id for the outer tag (id value must be unique on the page).
- text:       (required) text for the marquee.
- milli-sec:  (defaults to 20000 or 20 seconds) # of milliseconds to finish one full pass
- height:     (defaults to 28px) style height applied to outer tag.
- bg-color:   (defaults to system) background color applied to outer tag.
- text-color: (defaults to system) font color applied to outer tag.
- text-tag:   (defaults to p) HTML inner tag value (no &gt; and &lt;).
- margin:     (defaults to none) style applied to inner tag, if 5 then would look like 'margin 5px auto;'.
- weight:     (defaults to none) font-weight style applied to inner tag.

The above example of shortcode is rendered as follows:

```
<div class="gc-marquee" role="marquee" id="marq-1" aria-label="Short marquee text!" style="height: 80px;background-color: black;color: #dddddd;">
   <h3 class="gc-scrollingtext" aria-hidden="true" data-millisec="10000" style="margin: 15px auto;font-weight: bold;">Short marquee text!</h3>
</div>
```

## <div name='gc_type_writer'>gc_type_writer animation</div>

gc_type_writer animation is a combination of PHP (shortcode), Javascript and CSS. gc_type_writer displays text a letter or word at a time.

The following are examples of the shortcode:

`[gc_type_writer id="tw-1" text="Short typewriter text!" type="letter" milli-sec="60" bg-color="black" text-color="#dddddd" text-tag="h3" weight="bold"]`

or:

`[gc_type_writer id="tw-2" text="Short typewriter text!" type="word" milli-sec="450" bg-color="darkgray" text-color="red" text-tag="p" weight="bold"]`

The arguments are as follows:
- id:         (not require) assigns an id for the tag (id value must be unique on the page),
- text:       (required) text for the typewriter,
- type:       (default is letter) options of letter/word,
- milli-sec:  (default 50 or 1/20 seconds) # of milliseconds between typing,
- bg-color:   (system default) background color applied to the tag,
- text-color: (system default) font color applied to the tag,
- text-tag:   (default is p) HTML tag value,
- weight:     (defaults to none) font-weight style applied to the tag.

`<h3 id="tw-1" class="gc-show-once-on-scroll gc-type-writer" data-millisec="60" style="background-color: black;color: #dddddd;font-weight: bold;">Short typewriter text! </h3>`

or:

`<p id="tw-2" class="gc-show-once-on-scroll gc-word-writer" data-millisec="450" style="background-color: darkgray;color: red;font-weight: bold;">Short typewriter text! </p>`

## <div name='gc_slider'>gc_slider animation</div>

[gc_slider] returns the HTML code for an animated GC slider.
[gc_slider] is a two part shortcode as follows [gc_slider]content[/gc_slider].  The content is embedded and should be another list of shortcodes.  Also see the [gc_image_item] shortcode.
This is a wrapper for other shortcodes or content.  It renders a collection of items, all set to display: none (i.e. hidden).  The JavaScript loops through the items and and hides the previous and unhide the current item.

**Note:**

That [gc_slider] will remove `<br />` from the output.  If you want to use a **br** in the embedded content, try using a `<br/>` instead (removing the space).

[gc_slider] shortcode example:

[gc_slider type='image' aria_label='Beautiful sunrises on Lake Huron' milli_sec='5500' bg_color='#dddddd' text_color='brown']Your content here...[/gc_slider]

The arguments are as follows:
- id:         (not require) assigns an id for the tag (**'id'** value must be unique on the page),
- type:       (required, default none) type/role of slider, options are img/list,
- aria_label: (default 'Marketing images') accessibility value for the slider,
- milli_sec:  (default 5000 or 5 seconds) # of milliseconds to finish one full pass,
- header:     (default none) header for the slider,
- footer:     (default none) footer for the slider,
- bg_color:   (default none) background color applied to outer div tag,
- text_color: (default none) font color applied to outer div tag.

The above example of shortcode is rendered as follows:

```
<div  id="is-1" class='gc-slider' role='slider' aria-label="Beautiful sunrises on Lake Huron" style='color: brown;background-color: #dddddd;' onmouseover='gc_slider_hover( this )' onmouseout='gc_slider_hover_leave( this )' data-millisec='5500'>
    <div aria-hidden='true' class='gc-slider-header'>Sunrises</div>
    <div aria-hidden='true' class='gc-slider-items'>

Your content here...

    </div>
    <div aria-hidden='true' class='gc-slider-footer'></div>
    <div aria-hidden='true' class='gc-slider-counter'></div>
</div>
```

## <div name='gc_image_item'>gc_image_item</div>

[gc_image_item] is used with the [gc_slider] shortcode.  This displays an image on one half of the screen and the title on the other half.  Both the image and the title slide in on the **'image_side'**.  The animation is done by CSS @keyframes.  Added four new animations for this feature as follow:

- gc-fadeInLeft
- gc-fadeInLeftBig
- gc-fadeInRight
- gc-fadeInRightBig

**Note:**

That [gc_slider] will remove `<br />` from the output.  If you want to use a **br** in the embedded content, try using a `<br/>` instead (removing the space).

Example:

[gc_image_item id='ii-1' image_id='22' image_title='Beautiful sunrise' image_side='right' bg_color='#dddddd' text_color='brown']

The arguments are as follows:
- id:              (not require) assigns an id for the tag (**'id'** value must be unique on the page),
- image_id:        (default is none) id for an image, use either **'image_id'** or **'image_url'** to get image,
- image_title:     (required, default none) display message (title) beside the image,
- title_font_size: (required, default '60px') Font size of the image_title value,
- image_side:      (required, default 'right') which side the image is on, options right/left,
- image_url:       (default none) use either **'image_id'** or **'image_url'** to define which image,
- image_alt:       (default none) needed if used **'image_url'**, if **'image_id'** used, it can get the value from the image (if available),
- bg_color:        (default none) background color applied to title div tag,
- text_color:      (default none) font color applied to title div tag.

The above example of shortcode is rendered as follows:

```
<div  id="ii-1" class='gc-slider-item' role='img' style='color: black;background-color: #eeeeee;'>
    <div class='gc-fadeInRightBig gc-img-slider-title'>
        <p style='font-size: 60px;'>Beautiful sunrise</p>
    </div>
    <div class='gc-fadeInRight gc-img-slider-image'>
        <img src='http://localhost:9137/wp-content/uploads/2021/10/img_2768_2400-1024x768.jpg' alt='Sunrise on Lake Huron'/>
    </div>
</div>
```

## <div name='gc_slider-gc_image_item'>gc_slider and gc_image_item example</div>

Combine the [gc_slider] with the [gc_image_item] to create an image slider.

If one needs to apply additional CSS, then I suggest using an **'id'** for the slider for a reference selector.  Then I suggest the **'id'** might be best to be unique across the site.

Example:

```
[gc_slider id='is-1' type='image' aria_label='Beautiful sunrises on Lake Huron' title='Sunrises' milli_sec='5500' bg_color='#dddddd' text_color='brown']
[gc_image_item id='ii-1' image_id='1370' image_title='Beautiful sunrise' image_side='right' bg_color='#eeeeee' text_color='black']
[gc_image_item id='ii-2' image_id='1369' image_title='Another sunrise' image_side='left' bg_color='#eeeeee' text_color='brown']
[gc_image_item id='ii-3' image_id='1368' image_title='Beautiful sunrise' image_side='right' bg_color='#eeeeee' text_color='black']
[gc_image_item id='ii-4' image_id='1367' image_title='Another sunrise' image_side='left' bg_color='#eeeeee' text_color='brown']
[/gc_slider]
```

The above example of shortcode is rendered as follows:

```
<div id="is-1" class="gc-slider" role="slider" aria-label="Beautiful sunrises on Lake Huron" style="color: brown;background-color: #dddddd;" onmouseover="gc_slider_hover( this )" onmouseout="gc_slider_hover_leave( this )" data-millisec="5500">
	<div aria-hidden="true" class="gc-slider-header"></div>
	<div aria-hidden="true" class="gc-slider-items" role="image">

<div id="ii-1" class="gc-slider-item" role="img" style="color: black; background-color: rgb(238, 238, 238); display: table;">
	<div class="gc-fadeInRightBig gc-is-visible gc-img-slider-title">
		<p style="font-size: 60px;">Beautiful sunrise</p>
	</div>
	<div class="gc-fadeInRight gc-is-visible gc-img-slider-image">
		<img src="http://localhost:9137/wp-content/uploads/2021/10/img_2768_2400-1024x768.jpg" alt="Sunrise on Lake Huron">
	</div>
</div>

<div id="ii-2" class="gc-slider-item" role="img" style="color: brown; background-color: rgb(238, 238, 238); display: none;">
	<div class="gc-fadeInLeft gc-is-visible gc-img-slider-image">
		<img src="http://localhost:9137/wp-content/uploads/2021/10/img_2748_2400-1024x768.jpg" alt="Sunrise on Lake Huron">
	</div>
	<div class="gc-fadeInLeftBig gc-is-visible gc-img-slider-title">
		<p style="font-size: 60px;">Another sunrise</p>
	</div>
</div>

<div id="ii-3" class="gc-slider-item" role="img" style="color: black; background-color: rgb(238, 238, 238); display: none;">
	<div class="gc-fadeInRightBig gc-is-visible gc-img-slider-title">
		<p style="font-size: 60px;">Beautiful sunrise</p>
	</div>
	<div class="gc-fadeInRight gc-is-visible gc-img-slider-image">
		<img src="http://localhost:9137/wp-content/uploads/2021/10/img_2732_2400-1024x768.jpg" alt="Sunrise on Lake Huron">
	</div>
</div>

<div id="ii-4" class="gc-slider-item" role="img" style="color: brown; background-color: rgb(238, 238, 238); display: none;">
	<div class="gc-fadeInLeft gc-is-visible gc-img-slider-image">
		<img src="http://localhost:9137/wp-content/uploads/2021/10/img_0132_2400-1024x768.jpg" alt="Sunrise on Lake Huron">
	</div>
	<div class="gc-fadeInLeftBig gc-is-visible gc-img-slider-title">
		<p style="font-size: 60px;">Another sunrise</p>
	</div>
</div>

	</div>
	<div aria-hidden="true" class="gc-slider-footer"></div>
	<div aria-hidden="true" class="gc-slider-counter">1 of 4</div>
</div>
```

## <div name='gc_slider_item'>gc_slider_item</div>

[gc_slider_item] is used with the [gc_slider] shortcode.  
This shortcode wrappers content.  [gc_slider_item] is a two part shortcode as follows:

[gc_slider_item]content[/gc_slider_item]

The animation is done by CSS @keyframes.

**Note:**

That [gc_slider_item] will remove `<br />` from the output.  If you want to use a br in the imbedded content, try using a `<br/>` instead (remove the space).

Example:
```
[gc_slider_item id='si-1' animate='fade-right' bg_color='#dddddd' text_color='brown']
 <div style="display: table-cell; vertical-align: middle; heigth: 100px;">Hello World</div>
[/gc_slider_item]
```

The arguments are as follows:

- id:            An id for the outer tag (unique value on the page).
- type:          Type/role of slider item, option is img/list (default is none),
- animate:       Options for fade-in animation (default is none),
  - fade-left
  - fade-big-left
  - fade-right
  - fade-big-right
  - fade-in
  - fade-up
  - fade-down
- bg_color:      style background color applied to outer tag, default is none.
- text_color:    style font color applied to outer tag, default is none.
- border_color:  style for border, if value then 1px solid border, (default is none)

The above example of shortcode is rendered as follows:

```
<div id="si-1" class="gc-slider-item gc-fadeInLeft gc-is-visible" aria-roledescription="slide" role="article" style="color: brown; background-color: #eeeeee; display: table;">
  <div style="display: table-cell; vertical-align: middle; heigth: 100px;">Hello World</div>
</div>
```


## <div name='gc_slider-hand-crafted'>gc_slider - hand crafted content</div>

The [gc_slider] can also be used with hand crafted HTML content.  The key is to have slider items with the class of **gc-slider-item**.  For accessibility, I suggest the slider item to have a role of **listitem**. The following has two written content areas flying in from either direction.

```
[gc_slider id='ts-1' type='list' aria_label='Two projects' milli_sec='6000' bg_color='#eeeeee' text_color='navy']
<div class="gc-slider-item" role="listitem" style="display: none; min-height: 200px;">
 <div style="width: 50%; display: table-cell;">&nbsp;</div>
 <div class="gc-fadeInRight gc-is-visible" style="width: 50%; border: 1px solid navy; display: table-cell;">
  <h3 style="width: 100%; background-color: navy; color: white; text-align: center; margin: 0; padding: 10px 0;">Project 1</h3>
  <p>Nunc commodo lacinia ipsum, scelerisque cursus libero ullamcorper sed. Praesent fermentum nisl ac neque tristique porttitor. Sed lectus lacus, vestibulum at fermentum.</p>
 </div>
</div>
<div class="gc-slider-item" role="listitem" style="display: none; min-height: 200px;">
 <div class="gc-fadeInLeft gc-is-visible" style="width: 50%; border: 1px solid navy; display: table-cell;">
  <h3 style="width: 100%; background-color: navy; color: white; text-align: center; margin: 0; padding: 10px 0;">Project 2</h3>
  <p>Cras metus quam, condimentum uven rutrum ediam. Sed vehicula atfringnu lobortis fermentum.</p>
 </div>
 <div style="width: 50%; display: table-cell;">&nbsp;</div>
</div>
[/gc_slider]
```

The above example of shortcode is rendered as follows:

```
<div id="ts-1" class="gc-slider" role="slider" aria-label="Two projects" style="color: navy;background-color: #eeeeee;" onmouseover="gc_slider_hover( this )" onmouseout="gc_slider_hover_leave( this )" data-millisec="6000">
	<div aria-hidden="false" class="gc-slider-header"></div>
	<div aria-hidden="true" class="gc-slider-items" role="list">

<div class="gc-slider-item" role="listitem" style="display: none; min-height: 200px;">
<div style="width: 50%; display: table-cell;">&nbsp;</div>
<div class="gc-fadeInRight gc-is-visible" style="width: 50%; border: 1px solid navy; display: table-cell;">
<h3 style="width: 100%; background-color: navy; color: white; text-align: center; margin: 0; padding: 10px 0;">Project 1</h3>
<p>Nunc commodo lacinia ipsum, scelerisque cursus libero ullamcorper sed. Praesent fermentum nisl ac neque tristique porttitor. Sed lectus lacus, vestibulum at fermentum.</p>
<p></p></div>
</div>
<div class="gc-slider-item" role="listitem" style="display: table; min-height: 200px;">
<div class="gc-fadeInLeft gc-is-visible" style="width: 50%; border: 1px solid navy; display: table-cell;">
<h3 style="width: 100%; background-color: navy; color: white; text-align: center; margin: 0; padding: 10px 0;">Project 2</h3>
<p>Cras metus quam, condimentum uven rutrum ediam. Sed vehicula atfringnu lobortis fermentum.</p>
<p></p></div>
<div style="width: 50%; display: table-cell;">&nbsp;</div>
</div>

	</div>
	<div aria-hidden="false" class="gc-slider-footer"></div>
	<div aria-hidden="false" class="gc-slider-counter">2 of 2</div>
</div>
```

The [gc_slider] can also be used with 100% width HTML content.  The following has images flying in from either direction.

```
[gc_slider id='ts-1' type='list' aria_label='Two projects' milli_sec='6000' bg_color='#f9f9f9' text_color='navy']
<div class='gc-slider-item' role='listitem' style='display: none; min-height: 200px;'>
 <div class='gc-fadeInRight gc-is-visible' style='width: 100%; display: table-cell;'>
  <img src='http://localhost:9137/wp-content/uploads/2021/10/img_2748_2400.jpg' alt='Lake Huron Sunrise'>
  <h4 style='width: 100%; text-align: center; margin: 0; padding: 0;'>Lake Huron Sunrise</h4>
 </div>
</div>
<div class='gc-slider-item' role='listitem' style='display: none; min-height: 200px;'>
 <div class='gc-fadeInLeft gc-is-visible' style='width: 100%; display: table-cell;'>
  <img src='http://localhost:9137/wp-content/uploads/2021/10/img_0132_2400.jpg' alt='Lake Huron Sunrise'>
  <h4 style='width: 100%; text-align: center; margin: 0; padding: 0;'>Another Lake Huron Sunrise</h4>
 </div>
</div>
[/gc_slider]
```

## <div name='gc_box_posts'>gc_box_posts</div>

gc_box_posts is a PHP (shortcode) function and CSS, that lists posts in two formats.  The formats are as follows:
- rectangle: rectangular image with post title in white field,
- circle: post image inside of a circle, with title below.

Posts can be selected in any combination of three way:
- post_type: a custom post type,
- category:  a post category,
- tag:       a post tag.

The following is an example of the shortcode:

`[gc_box_posts format='rectangle' category_slug='meetings' tag_slug='2020' posts_per_row=3 showposts=6]`

or

`[gc_box_posts format='circle' category_slug='hnv-blogs' showposts=5]`

The arguments are as follows:
- format:        (default is rectangle) rectangle or circle,
- post_type:     (default to none) a custom post type,
- category_slug: (default to none) a post category slug or comma separated slugs, if blank the latest posts,
- tag_slug:      (default to none) a post tag slug or comma separated slugs, if blank then see category_slug
- posts_per_row: (default is 5) the number of posts displayed in a row,
- showposts:     (default is 5) the number of posts to display.

The shortcode is rendered as follows:

```
<div class="gc-box-item" role="cell">
    <a href="http://localhost:9100/index.php/2020/03/04/connected-vehicles-the-road-ahead-with-sanjay-khunger/">
        <div class="gc-rect-image"><img src="http://localhost:9100/wp-content/uploads/2020/06/cv-165px.jpg" alt="Connected Vehicle"></div>
        <div class="gc-rect-content"><p>Connected Vehicles: The Road Ahead ...</p></div>
    </a>
</div>
```
or
```
<div class="gc-box-item" role="cell">
    <a href="http://localhost:9100/index.php/2021/09/23/different-cultural-mindsets/">
        <div class="gc-circle-tag"><img src="http://localhost:9100/wp-content/uploads/2021/09/no-photo-225x300.jpg" alt="avatar"></div>
        <p>Different Cultural Mindsets</p>
    </a>
</div>
```

## <div name='gc_posts_slider'>gc_posts_slider</div>

[gc_posts_slider] returns the HTML code for a GC animate a slider.  The
posts displayed can be a category, tag or custom post type.

Example:

`[gc_posts_slider id='ps-1' aria_label='Latest Meetings' category_slug='meetings' tag_slug='2020' show_posts=5 border_color='red']`

Such that:
- id:           An id for the outer tag (unique value on the page).
- type:         Type/role of slider, option is img/list (default is none this is required),
- aria_label:   Accessibility value for the slider (default is none),
- milli_sec:    # of milliseconds to finish one full pass (default 6000 or 6 seconds),
- header:       Header for the slider (default is none),
- footer:       Footer for the slider (default is none),
- bg_color:     style background color applied to outer tag (default is none),
- text_color:   style font color applied to outer tag (default is none),
- border_color: style for border, if value then 1px solid border (default is none),
- animate:      Options for fade animation (default is fade-right),
  - fade-left
  - fade-big-left
  - fade-right
  - fade-big-right
  - fade-in
  - fade-up
  - fade-down
- post_type:    a custom post type (default to none),
- category_slug: a post category slug or comma separated slugs (default is none), if blank the latest posts
- tag_slug:     a post tag slug or comma separated slugs (default is none), if blank then see category_slug
- show_posts:   the number of posts to displayed (the default is 5),
- show_date:    include the date, option true/false (default is true),
- show_author:  include the author, option true/false (default is true),
- orderby:      order by option (default is 'date'),
- order:        order direction option DESC/ASC (default is 'DESC')


## <div name='gc_year'>gc_year</div>

gc_get_season is a PHP (shortcode) function that returns the current year.

The following is an example of the shortcode:

`[gc_year]`


## <div name='gc-is-mega-sub-menu'>GC Mega-menu .gc-is-mega-sub-menu</div>

Mega-menu is a menu that expands across the page (not so much down the page).  The mega-menu is a possible solution of a long menu dropdown or navigating sub-sub-menus.

Unfortunately, menu CSS varies greatly from theme to theme, so I have coded 2 pure CSS solutions to create mega-menu dropdowns for the 2020 and 2022 themes.  Also, I give no guarantee that when all is done this will work.  For example, I don't think the 2022 mega-menu CSS will work if the menu is aligned right.  For detail instruction click the following link:

[GC Mega-Menu Documentation](https://github.com/PHuhn/WordPress-Child-Theme-Addons/wiki/Mega-Menu-Documentation)
