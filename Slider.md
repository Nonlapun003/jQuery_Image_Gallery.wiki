# jQeury.Slider

##Install
    Insert this code before tag </head>
```html
`<script src="//ajax.googleapis.com/ajax/libs/jquery/1.7.2/jquery.min.js"></script>
<script src="/jqeury.fast-Slider/jquery.fast-Slider.js"></script>`
```
Create slider stylesheet
```html
`demo {
    width: 400px;
    height: 200px;
    padding: 0 30px;
}
demo ul, #demo li {
    margin: 0;
    padding: 0;
}
demo img {
    margin: 0;
    padding: 0;
    border: 0;
}
```
// Next buttom
```html
.next {
    position: absolute;
    top: 0;
    bottom: 0;
    right: 0;
    width: 30px;
    cursor: pointer;
    background: url(/images/slider-next.png) no-repeat center #fff;
    z-index: 1;
}
```
// Prev buttom
```html
.prev {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    width: 30px;
    cursor: pointer;
    background: url(/images/slider-prev.png) no-repeat center #fff;
    z-index: 1;
}`
```
Then, you need to create your slider
```html
`<div id="demo">
    <a href="#" class="next"></a>
    <a href="#" class="prev"></a>
    <ul>
        <li><img src="http://lorempixel.com/200/100/" border="0"></li>
        <li><img src="http://lorempixel.com/200/100/" border="0"></li>
        <li><img src="http://lorempixel.com/200/100/" border="0"></li>
        <li><img src="http://lorempixel.com/200/100/" border="0"></li>
        <li><img src="http://lorempixel.com/200/100/" border="0"></li>
        <li><img src="http://lorempixel.com/200/100/" border="0"></li>
    </ul>
</div>`
```
##Configuration
```html
`$(document).ready(function() {
    $('#demo').Slider({
        next_bt: '.next', // next buttom class
        prev_bt: '.prev', // prev buttom class
        bt_hide: false, // hide buttom on no list
        type: false, // Slider type: false = only slider, gallary = slider & gallary
        hs: false, // Set height to box on max height element
        duration: 1000, // Slider animation speed on mc
        debug: false, // Debug mode
        circle: false // Circle mode
    });
});`
```
###Demo 1
     Slider default
```html
` $(document).ready(function(){
              $('#demo1').Slider();
            });`


![](https://www.img.in.th/images/2330e0f2943aaecb3531ee0dab341810.png)
```
###Demo 2
Slider gallary mode
```html
`  $(document).ready(function(){
              $('#demo2').Slider({type:'gallary'});
            });`

![](https://www.img.in.th/images/91a9001a57bc48491350013e8742423f.png)
```
###Demo 3
    Slider circle mode 
```html
`$(document).ready(function(){
              $('#demo3').Slider({circle:true});
            });`

![](https://www.img.in.th/images/4a77f02834150dfc3d192b120811c533.png)
```


## Reference
- [jQeury.Slider](https://github.com/CreoArt/jquery.fast-Slider#jqeuryslider)
- [Demo slider](http://creoart.org/jquery.fast-Slider/)




