# EasyZoom, jQuery image zoom plugin

## Description
EasyZoom is an elegant, highly optimised jQuery image zoom and panning plugin based on the original work by Alen Grakalic. EasyZoom supports touch-enabled devices and is easily customisable with CSS.

### Setup
**HTML**

EasyZoom does not rely on a specific markup structure but it is important that the EasyZoom target element              (``<div class="easyzoom">``) only contains a link to the large image and the smaller image. Any other elements within the EasyZoom target must not affect its layout, E.G. elements that are positioned absolutely.

```HTML
<div class="easyzoom">
    <a href="images/zoom.jpg">
        <img src="images/standard.jpg" alt="" />
    </a>
</div>
```
**CSS**

The EasyZoom target element must 'shrink wrap' the smaller image, this can be achieved either by floating it or by displaying it as an inline block. Extra white space below the image (usually caused by the line box the image sits within) can be removed either by displaying it at block level or changing its position within the line box.

Take a look at the included easyzoom.css for more information on styling EasyZoom.

```CSS
/* Shrink wrap strategy 1 */
.easyzoom {
    float: left;
}
.easyzoom img {
    display: block;
}


/* Shrink wrap strategy 2 */
.easyzoom {
    display: inline-block;
}
.easyzoom img {
    vertical-align: bottom;
}
```
**JavaScript**

The EasyZoom plugin is instantiated as any other jQuery plugin and an instances API can be accessed via element data. EasyZoom is also AMD and CommonJS compatible.

```JavaScript
// Instantiate EasyZoom instances
var $easyzoom = $('.easyzoom').easyZoom();

// Get an instance API
var api = $easyzoom.data('easyZoom');
```

####Options

Global options can be specified via the standard jQuery plugin interface or as data attributes on individual EasyZoom elements. Remember that camelCase options should be written as hyphen-separated attributes, for example the preventClicks option would be defined on the element with the data-prevent-clicks attribute.


<a data-flickr-embed="true"  href="https://www.flickr.com/photos/148838027@N06/30608528972/in/dateposted-public/" title="Screenshot (36)"><img src="https://c5.staticflickr.com/6/5463/30608528972_eb3e0f29f8_b.jpg" width="655" height="517" alt="Screenshot (36)"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>
#####API

**.show([MouseEvent|TouchEvent], [Boolean])**

Displays the zoom image flyout. Optionally takes an instance of a [mouse](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) or [touch event](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent) and can be set to only display the flyout if the mouse is over the target.

**.hide()**

Removes the zoom image flyout.

**.teardown()**

Removes all events and elements created and attached by EasyZoom.

**.swap(standardSrc, zoomSrc, [srcset])**

Easily switch the standard and zoom image sources. To display retina images via the srcset attribute, use the optional srcset argument.

#Example

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/148838027@N06/30669487882/in/photolist-NJa9eQ" title="bandicam 2016-11-05 13-17-07-401"><img src="https://c3.staticflickr.com/6/5607/30669487882_8dc28278f3_b.jpg" width="1024" height="578" alt="bandicam 2016-11-05 13-17-07-401"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>


<a href="https://github.com/i-like-robots/EasyZoom">
     <img style="position:absolute; top:0; right:0;border:0;
     "src="https://s3.amazonaws.com/github/ribbons/forkme_right_darkblue_121621.png" alt="Fork me on GitHub">
</a>

<script src="https://code.jquery.com/jquery-1.10.2.min.js"></script>

<script src="dist/easyzoom.js"></script>

<script>
		// Instantiate EasyZoom instances
		var $easyzoom = $('.easyzoom').easyZoom();

		// Setup thumbnails example
		var api1 = $easyzoom.filter('.easyzoom--with-thumbnails').data('easyZoom');

		$('.thumbnails').on('click', 'a', function(e) {
			var $this = $(this);

			e.preventDefault();

			// Use EasyZoom's `swap` method
			api1.swap($this.data('standard'), $this.attr('href'));
		});

		// Setup toggles example
		var api2 = $easyzoom.filter('.easyzoom--with-toggle').data('easyZoom');

		$('.toggle').on('click', function() {
			var $this = $(this);

			if ($this.data("active") === true) {
				$this.text("Switch on").data("active", false);
				api2.teardown();
			} else {
				$this.text("Switch off").data("active", true);
				api2._init();
			}
		});
	</script>