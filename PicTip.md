# jQuery PicTip

jQuery PicTip is a plugin that adds handy tooltips to your images, slideshows, sliders and more.

![](https://github.com/Nonlapun003/jQuery_Image_Gallery/blob/master/example-images/pictip_1.png)

## Features

* Easy configuration and customization
* Easy integration with slideshows, sliders, 360 views, and more
* Support for captions and bubble tooltips
* Add any content type to tooltips/captions
* Event type options (hover/click)
* Change tooltip position relative to spot
* Create spots with your own HTML markup
* CSS transitions/Animations are supported
* Built with performance in mind
* Responsive-friendly
* Very small (just 4kb minified)

## Getting Started

* Include the jQuery library and the PicTip plugin on your page. It can also be installed using

`bower install jquery-pictip`

* Call the pictip() method on the jQuery element that contains your image(s). 

Let me show you an example:

## The HTML

`<div id="pictip-demo"> </div>`

## The CSS

```HTML
#pictip-demo{
          position: relative;
        }
        .spot{
          /* make it look pretty */
        }
        .spot-tooltip{
          /* make it look pretty */
        }
```

## The JavaScript

```HTML
$("#pictip-demo").pictip({
            spots: [{
              top: '50px',
              left: '20px',
              content: 'Hello!',
              tooltipPosition:'br' //bottom-right
            }]
          });
```


![](https://github.com/Nonlapun003/jQuery_Image_Gallery/blob/master/example-images/pictip_2.png)

## Reference

* [jQuery PicTip](http://dfernandeza.github.io/pictip/)

