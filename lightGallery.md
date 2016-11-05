# lightbox gallery plugin for jQuery. 

![](https://raw.githubusercontent.com/sachinchoolur/lightGallery/master/lib/lg.png)

## Main features
1. Fully responsive.
2. Modular architecture with built in plugins.
3. Touch and support for mobile devices.
4. Mouse drag supports for desktops.
5. Double-click/Double-tap to see actual size of the image.
6. Animated thumbnails.
7. Social sharing.
8. Youtube Vimeo Dailymotion VK and html5 videos Support.
9. 20+ Hardware-Accelerated CSS3 transitions.
10. Dynamic mode.
11. Full screen support.
12. Supports zoom.
13. Browser history API.
14. Responsive images.
15. HTML iframe support.
16. Multiple instances on one page.
17. Easily customizable via CSS (SCSS) and Settings.
18. Smart image preloading and code optimization.
19. Keyboard Navigation for desktop.
20. Font icon support.
21. And many more.

##Browser support

    lightgallery supports all major browsers including IE 8 and above..

##Installation

###Install with Bower

     You can install lightgallery using the Bower package manager.
           $ bower install lightgallery --save
###npm
   You can also find lightgallery on npm.
      $ npm install lightgallery
     Download from Github

You can also directly download lightgallery from github.

###Cdnjs

   If you prefer to use a CDN you can load files via cdnjs

##Include CSS and Javascript files

      First of all add lightgallery.css in the <head> of the document.
```html
   <head>
        <link type="text/css" rel="stylesheet" href="css/lightGallery.css" /> 
   </head>
```
     Then include jQuery and lightgallery.min.js into your document. If you want to include any lightgallery plugin you can include it after lightgallery.min.js.
```html
<body>
    ....

    <!-- jQuery version must be >= 1.8.0; -->
    <script src="jquery.min.js"></script>

    <!-- A jQuery plugin that adds cross-browser mouse wheel support. (Optional) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-mousewheel/3.1.13/jquery.mousewheel.min.js"></script>

    <script src="js/lightgallery.min.js"></script>

    <!-- lightgallery plugins -->
    <script src="js/lg-thumbnail.min.js"></script>
    <script src="js/lg-fullscreen.min.js"></script>
</body>  
```

     lightGallery also supports AMD, CommonJS and ES6 modules. When you use AMD make sure that lightgallery.js is loaded before lightgallery modules.
```html
`require(['./lightgallery.js'], function() {
    require(["./lg-zoom.js", "./lg-thumbnail.js"], function(){
        $("#lightgallery").lightGallery(); 
    });
});`
```
##The markup

     lightgallery does not force you to use any kind of markup. you can use whatever markup you want. But i suggest you to use the following markup. Here you can find the detailed examples of deferent kind of markups.
```html
`<div id="lightgallery">
  <a href="img/img1.jpg">
      <img src="img/thumb1.jpg" />
  </a>
  <a href="img/img2.jpg">
      <img src="img/thumb2.jpg" />
  </a>
  ...
</div>`
```
##Call the plugin

Finally you need to initiate the gallery by adding the following code.
```js
`<script type="text/javascript">
    $(document).ready(function() {
        $("#lightgallery").lightGallery(); 
    });
</script>`
```

##Gallery with animated thumbnails
       Lightgallery allows you to create animated thumbnails for your gallery with the help of thumbnail plugin. It supports touch swipe navigation on touchscreen devices as well as mouse drag for desktops. It also allows users to navigate between thumbnails via swipe of their fingers or mouse drag.

![](https://www.img.in.th/images/bf8c90ec0e9ddcde5c61d9aafb70eb9f.png)

![](https://www.img.in.th/images/2d60e7769014db3c679c542af65f4b29.png)

##Plugin dependency
Lightgallery require the thumbnail plugin to be included in your document.

##HTML structure
```html
`<div id="aniimated-thumbnials">
  <a href="img/img1.jpg">
    <img src="img/thumb1.jpg" />
  </a>
  <a href="img/img2.jpg">
    <img src="img/thumb2.jpg" />
  </a>
  ...
</div>`
```
##Javascript
```js
`$('#aniimated-thumbnials').lightGallery({
    thumbnail:true
}); `
```
##Gallery without animated thumbnails

![](https://www.img.in.th/images/bf8c90ec0e9ddcde5c61d9aafb70eb9f.png)

![](https://www.img.in.th/images/fb190bf2d5536562efe8a442ad576c94.png)


##Plugin dependency
    Lightgallery require the thumbnail plugin to be included in your document.

##HTML structure
```html
`<div id="aniimated-thumbnials">
  <a href="img/img1.jpg">
    <img src="img/thumb1.jpg" />
  </a>
  <a href="img/img2.jpg">
    <img src="img/thumb2.jpg" />
  </a>
  ...
</div>`
```
##Javascript
```js
`$('#aniimated-thumbnials').lightGallery({
    thumbnail:true,
    animateThumb: false,
    showThumbByDefault: false
}); `
```
## Reference 
- [light Gallery](http://sachinchoolur.github.io/lightGallery/demos/)
- [light Demo](https://github.com/sachinchoolur/lightGallery#download-from-github)