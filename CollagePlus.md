# CollagePlus

Create an image gallery like Google+ Albums or Flickr profile pages.

![](https://github.com/Nonlapun003/jQuery_Image_Gallery/blob/master/example-images/CollagePlus_1.png)

## Basic Usage

```HTML

    // example HTML image gallery
    <div class="Collage">
        <img src="example1.jpg" />
        <img src="example2.jpg" />
        <img src="example3.jpg" />
    </div>

    // collagePlus-ify it!
    $('.Collage').collagePlus();
```

## Getting Started

```HTML
/* In your CSS */
.Collage{

    /* define how much padding you want in between your images */
    padding:10px;

    }

.Collage img{

    /* ensures padding at the bottom of the image is correct */
    vertical-align:bottom;

    /* hide the images until the plugin has run. the plugin will reveal the images*/
    opacity:0;

    }
```

Ensure you have no whitespace between your image tags for a clean grid.
```HTML
<!-- In your HTML -->
<div class="Collage">
<img src="http://placehold.it/350x150"><img src="http://placehold.it/400x300"><img src="http://placehold.it/290x800">
</div>
```

Alternatively, use the jquery.removeWhitespace.js plugin in the extras directory to do this for you e.g.
```HTML
$('.Collage').removeWhitespace().collagePlus();
```

You may want to run the plugin with an image loader like https://github.com/desandro/imagesloaded,
 alternatively you can try it with
```HTML
$(window).load(function () {
    $('.Collage').collagePlus();
});
```

## Reference

* [CollagePlus](http://collageplus.edlea.com/)
* [Demo CollagePlus](http://collageplus.edlea.com/example.html)

