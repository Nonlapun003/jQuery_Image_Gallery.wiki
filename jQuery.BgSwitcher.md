# jQuery.BgSwitcher 

Switch the background image with using effect.

## Installation

You can install jquery-fullsizable by using ฺ[Bower](https://bower.io/).

bower install jquery background switcher

## Demo

![](https://github.com/Nonlapun003/jQuery_Image_Gallery/blob/master/example-images/switch_1.png)

![](https://github.com/Nonlapun003/jQuery_Image_Gallery/blob/master/example-images/switch_2.png)

![](https://github.com/Nonlapun003/jQuery_Image_Gallery/blob/master/example-images/switch_3.png)

## Usage

```HTML
<div class="box">
  
<p>Lorem ipsum dolor sit amet.</p>

</div>

$(".box").bgswitcher({

  images: ["pic1.jpg", "pic2.jpg", "pic3.jpg"],

  ... Something Config ...

});
```

For example, if you want to disable the loop of switching:

```HTML
$(".box").bgswitcher({
  
images: ["pic1.jpg", "pic2.jpg", "pic3.jpg"],

  loop: false

});
```
## Effect Types

### Built-In effect types

   -fade
   
   -blind

   -clip

   -slide

   -drop

   -hide (No effect)

### Adding the effect type

First, define effect with using the $.BgSwitcher.defineEffect().

```HTML
$.BgSwitcher.defineEffect("extraSlide", function($el) {

  $el.animate({left: $el.width()}, this.config.duration, this.config.easing);

});
```
Then, specify the effect name that you added.

```HTML
$(".box").bgswitcher({
  
images: ["pic1.jpg", "pic2.jpg", "pic3.jpg"],

  effect: "extraSlide"

});
```

## Calling the Methods


Support the method calls like jQuery UI Widget.

`$(".box").bgswitcher("method name");`


 Example    for select with button:

```HTML
var $el = $(".box").bgswitcher({
  
images: ["foo.jpg", "bar.jpg", "baz.jpg"]

});

$("button").on("click", function() {
  
$el.bgswitcher("select", 1); // bar.jpg

});
```

## Dependencies

Requires jQuery 1.7.x or higher.

## Support browsers

   -IE7+

   -and modern browsers

   -Mobile Safari

## Running the Tests

Setup the modules required for testing.

    git submodule update --init --recursive

You can testing in two ways:

   -Open the test/index.html in the Web browser
   
   -Command Line Testing with the PhantomJS

   -phantomjs lib/mocha-phantomjs/lib/mocha-phantomjs.coffee test/index.html


## Reference

[BgSwitch Gallery](http://rewish.github.io/jquery-bgswitcher/)

[BgSwitch Demo](https://github.com/rewish/jquery-bgswitcher/blob/master/README.md)