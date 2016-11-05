# jQuery nanoGALLERY

Image gallery simplified. Touch enabled, responsive, justified/cascading/grid layout and it supports cloud storage. Featuring multi-level navigation in albums, lightbox, combinable hover effects on thumbnails, slideshow, fullscreen, pagination, image lazy load, themes, deep linking, browser back/forward navigation, i18n, and pulling in Flickr, Picasa and Google+ photo albums among others.

## Setup

**1. Download the script and include the JS and CSS files in the <HEAD> of your HTML page**

First include the jQuery library (if it is not already present in your page):
```HTML
<script type="text/javascript" src="http://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
```
Then, include the CSS and JS files:
```HTML
 <link href="css/nanogallery.min.css" rel="stylesheet" type="text/css">
 <script type="text/javascript" src="jquery.nanogallery.min.js"></script>
```

**2. Setup your HTML in the <BODY> and initialize the nanoGALLERY script**

Setup of the plugin differs depending on the usage method:

* Cloud Storage / Online Photo Sharing Website: 
   - Flickr Storage
     **Set up your HTML:**

       Put a ``<DIV>`` element in the ``<BODY>`` of your HTML page where you want the gallery to be displayed.

       ```HTML
       <div id="nanoGallery1"></div>
       ```
 
     **Initialize the script:**
```JAvaScript
       $(document).ready(function () {
          $("#nanoGallery1").nanoGallery({
            kind: 'flickr',
            userID: '34858669@N00'
          });
       });
```
**To retrieve your Flickr user ID, use this page -> ** [Flickr userID](https://www.flickr.com/services/api/explore/flickr.people.findByUsername)

*Self hosted images
   - nanoPhotosProvider

     **Use the extension nanoPhotosProvider**

     **nanoPhotosProvider** is an extension to publish your self-hosted photos simply and automatically to nanoGALLERY.
     The content of the gallery is provided on demand when browsing the albums.
     Thumbnails are generated automatically.
     **nanoPhotosProvider** is a PHP application. It must be installed on your web server.
     
     **Script example:**
 ```JavaScript
 jQuery(document).ready(function () {
      jQuery("#nanoGallery1").nanoGallery({
          thumbnailWidth: 150,
          thumbnailHeight: 150,
          kind: 'json',
          jsonProvider: 'http://mywebsever.com/mypath/nanoPhotosProvider/nanoPhotosProvider.php',
        });
      });
 ```

       - Use inline elements

Use a list of images using HREF attribute

**Set up your HTML:**

Put a ``<DIV>`` element in the ``<BODY>`` of your HTML page where you want the gallery to be displayed.
And add some ``<A>`` elements to this container. Each element points to one image.

```HTML
  <div id="nanoGallery3">
      <a href="img_01.jpg" data-ngthumb="img_01t.jpg" data-ngdesc="Description1">Title Image1</a>
      <a href="img_02.jpg" data-ngthumb="img_02ts.jpg" data-ngdesc="Image 2 description">Title Image2</a>
      <a href="img_03.jpg" data-ngthumb="img_03t.jpg">Title Image3</a>
  </div>
```      

**Initialize the script:**

```Javascript
  $(document).ready(function () {
      $("#nanoGallery3").nanoGallery({
          itemsBaseURL:'http://brisbois.fr/nanogallery/demonstration/'
      });
  });
```

**API**

Define the list of images using API

  **Set up your HTML:**

Put a ``<DIV>`` element in the ``<BODY>`` of your HTML page where you want the gallery to be displayed.


  ``<div id="nanoGallery4"></div>``
        
  **Initialize the script:**

Use the items parameter to set the list of images.
```Javascript
  $(document).ready(function () {
    $("#nanoGallery4").nanoGallery({
        thumbnailWidth:100,thumbnailHeight:100,
        items: [
            {
                // image url
                src: 'demonstration/img_01.jpg',		
                // thumbnail url
                srct: 'demonstration/img_01t.jpg',		
                // Title
                title: 'image 1',
                // Description
                description : 'image 1 description'		
            },
            {
                src: 'demonstration/img_02.jpg',
                srct: 'demonstration/img_02t.jpg',
                title: 'image 2' 
            }
        ]
    });
  });
  ```
##Example

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/148838027@N06/30155305864/in/dateposted-public/" title="Screenshot (45)"><img src="https://c1.staticflickr.com/6/5538/30155305864_87f7a84516_b.jpg" width="1024" height="505" alt="Screenshot (45)"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

<div id="nanoGallery"></div>

<jQuery("#nanoGallery").nanoGallery({
  kind: 'flickr',
  userID: '51035555243@N01',
  thumbnailWidth: 100,
  thumbnailHeight: 100,
  thumbnailLabel: {
    display: true,
    position: 'overImageOnBottom'
  },
  thumbnailDisplayInterval:10,
  thumbnailDisplayTransition:true,
  paginationMaxLinesPerPage:5,
  thumbnailHoverEffect:[{'name':'slideUp','duration':300},{'name':'borderLighter'}]
});>

###Reference

[nanoGALLERY](http://nanogallery.brisbois.fr)
     