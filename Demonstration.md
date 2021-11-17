# Demonstration

To demonstrate the animation, create a page and paste the following HTML blocks.

Come to this page and view the raw text for this page.  Copy from the 3 back ticks at the top to the 3 back ticks at the bottom.  In WordPress add a page and title it **GiveCamp Demo**.  Click on the **Options** icon (3 vertical . in upper right corner), and select **Code editor**.  In the editor area paste the raw content.  In the **Options** menu select **Visual editor**.  Save and publish and view the page.

```
<!-- wp:heading {"textAlign":"center"} -->
<h2 class="has-text-align-center">Fade always</h2>
<!-- /wp:heading -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-on-scroll gc-fade-in"} -->
<p class="has-text-align-center gc-show-on-scroll gc-fade-in"><strong>Fade in</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-on-scroll gc-fade-up"} -->
<p class="has-text-align-center gc-show-on-scroll gc-fade-up"><strong>Fade up</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-on-scroll gc-fade-down"} -->
<p class="has-text-align-center gc-show-on-scroll gc-fade-down"><strong>Fade down</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-on-scroll gc-fade-right"} -->
<p class="has-text-align-center gc-show-on-scroll gc-fade-right"><strong>Fade right</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-on-scroll gc-fade-left"} -->
<p class="has-text-align-center gc-show-on-scroll gc-fade-left"><strong>Fade left</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:columns -->
<div class="wp-block-columns"><!-- wp:column -->
<div class="wp-block-column"><!-- wp:paragraph {"className":"gc-show-on-scroll gc-fade-right"} -->
<p class="gc-show-on-scroll gc-fade-right"><i class="fa fa-5x fa-pencil"></i></p>
<!-- /wp:paragraph --></div>
<!-- /wp:column -->

<!-- wp:column -->
<div class="wp-block-column"><!-- wp:heading {"textAlign":"center","level":5,"className":"gc-show-on-scroll gc-fade-left"} -->
<h5 class="has-text-align-center gc-show-on-scroll gc-fade-left">Fade left</h5>
<!-- /wp:heading --></div>
<!-- /wp:column --></div>
<!-- /wp:columns -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:heading {"textAlign":"center"} -->
<h2 class="has-text-align-center">Fade Once</h2>
<!-- /wp:heading -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-once-on-scroll gc-fade-in"} -->
<p class="has-text-align-center gc-show-once-on-scroll gc-fade-in"><strong>Fade in</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-once-on-scroll gc-fade-up"} -->
<p class="has-text-align-center gc-show-once-on-scroll gc-fade-up"><strong>Fade up</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-once-on-scroll gc-fade-down"} -->
<p class="has-text-align-center gc-show-once-on-scroll gc-fade-down"><strong>Fade down</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-once-on-scroll gc-fade-right"} -->
<p class="has-text-align-center gc-show-once-on-scroll gc-fade-right"><strong>Fade right</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:paragraph {"align":"center","className":"gc-show-once-on-scroll gc-fade-left"} -->
<p class="has-text-align-center gc-show-once-on-scroll gc-fade-left"><strong>Fade left</strong></p>
<!-- /wp:paragraph -->

<!-- wp:spacer -->
<div style="height:100px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:heading {"textAlign":"center"} -->
<h2 class="has-text-align-center">Counter</h2>
<!-- /wp:heading -->

<!-- wp:columns -->
<div class="wp-block-columns"><!-- wp:column -->
<div class="wp-block-column"><!-- wp:heading {"textAlign":"center","level":3,"textColor":"secondary"} -->
<h3 class="has-text-align-center has-secondary-color has-text-color">Cups of Coffee</h3>
<!-- /wp:heading -->

<!-- wp:shortcode -->
[gc_counter id="cups-1" start="1000" end="2000" inc="50" interval="80"]
<!-- /wp:shortcode --></div>
<!-- /wp:column -->

<!-- wp:column -->
<div class="wp-block-column"><!-- wp:heading {"textAlign":"center","level":3,"textColor":"secondary"} -->
<h3 class="has-text-align-center has-secondary-color has-text-color">Mugs of Hot Chocolate</h3>
<!-- /wp:heading -->

<!-- wp:shortcode -->
[gc_counter id="mugs-2" start="100" end="200" inc="5" interval="100"]
<!-- /wp:shortcode --></div>
<!-- /wp:column --></div>
<!-- /wp:columns -->

<!-- wp:spacer {"height":50} -->
<div style="height:50px" aria-hidden="true" class="wp-block-spacer"></div>
<!-- /wp:spacer -->

<!-- wp:heading {"textAlign":"center"} -->
<h2 class="has-text-align-center">Year</h2>
<!-- /wp:heading -->

<!-- wp:columns -->
<div class="wp-block-columns"><!-- wp:column -->
<div class="wp-block-column"><!-- wp:paragraph {"align":"right"} -->
<p class="has-text-align-right">The current year is:</p>
<!-- /wp:paragraph --></div>
<!-- /wp:column -->

<!-- wp:column -->
<div class="wp-block-column"><!-- wp:shortcode -->
[gc_year]
<!-- /wp:shortcode --></div>
<!-- /wp:column --></div>
<!-- /wp:columns -->

<!-- wp:group {"className":"gc-marquee"} -->
<div class="wp-block-group gc-marquee"><!-- wp:shortcode -->
[gc_marquee text="The quick brown fox jumps over the lazy dog." milli-sec="8000"]
<!-- /wp:shortcode --></div>
<!-- /wp:group -->

<!-- wp:group {"align":"full","className":"gc-marquee"} -->
<div class="wp-block-group alignfull gc-marquee"><!-- wp:shortcode -->
[gc_marquee text="The quick brown fox jumps over the lazy dog." text-tag="h4" bg-color="gray" height="80" margin="20" milli-sec="10000"]
<!-- /wp:shortcode --></div>
<!-- /wp:group -->

<!-- wp:group -->
<div class="wp-block-group"><!-- wp:heading {"textAlign":"center","level":3} -->
<h3 class="has-text-align-center">Hand crafted sliders</h3>
<!-- /wp:heading -->

<!-- wp:shortcode -->
[gc_slider id='ts-1' type='list' aria_label='Two projects' milli_sec='6000' bg_color='#eeeeee' text_color='navy' border_color='navy']
<div class="gc-slider-item" role="listitem" style="display: none; height: 190px;">
 <div class="gc-fadeInRightBig gc-is-visible gc-img-slider-title" style="background-color: navy; color: white;">
  <h3>Project 1</h3>
 </div>
 <p class="gc-fadeInRight gc-is-visible" style="width: 50%; border: 1px solid navy; display: table-cell;">Nunc commodo lacinia ipsum, scelerisque cursus libero ullamcorper sed. Praesent fermentum nisl ac neque tristique porttitor. Sed lectus lacus, vestibulum at fermentum.</p>
</div>
<div class="gc-slider-item" role="listitem" style="display: none; height: 190px;">
 <p class="gc-fadeInLeft gc-is-visible" style="width: 50%; border: 1px solid navy; display: table-cell;">Cras metus quam, condimentum uven rutrum ediam. Sed vehicula atfringnu lobortis fermentum.</p>
 <div class="gc-fadeInLeftBig gc-is-visible gc-img-slider-title" style="background-color: navy; color: white;">
  <h3>Project 2</h3>
 </div>
</div>
[/gc_slider]
<!-- /wp:shortcode --></div>
<!-- /wp:group -->

<!-- wp:group -->
<div class="wp-block-group"><!-- wp:shortcode -->
[gc_slider id='ts-1' type='list' aria_label='Two projects' milli_sec='6000' bg_color='#eeeeee' text_color='navy']
[gc_slider_item id='ts1-si-1' type='listitem' animate='fade-right' bg_color='#dddddd' text_color='brown' border_color='navy']
<h3 style="width: 100%; background-color: navy; color: white; text-align: center; margin: 0; padding: 10px 0;">Project 1</h3>
<p style="min-height: 90px;">Nunc commodo lacinia ipsum, scelerisque cursus libero ullamcorper sed. Praesent fermentum nisl ac neque tristique porttitor. Sed lectus lacus, vestibulum at fermentum.</p>
[/gc_slider_item]
[gc_slider_item id='ts1-si-2' type='listitem' animate='fade-left' bg_color='#dddddd' text_color='brown' border_color='navy']
<h3 style="width: 100%; background-color: navy; color: white; text-align: center; margin: 0; padding: 10px 0;">Project 2</h3>
<p style="min-height: 90px;">Cras metus quam, condimentum uven rutrum ediam. Sed vehicula atfringnu lobortis fermentum.</p>
[/gc_slider_item]
[/gc_slider]
<!-- /wp:shortcode --></div>
<!-- /wp:group -->
```
