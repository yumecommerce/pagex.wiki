Slider element is basically the number of repeated Inner Row elements. In slider settings, you can add slides and specify the basic design for slider elements like navigation pagination number of slider per view and etc.

Inner Row inside a slide has no additional styles so you have full control over the design of your slide. If you wish to create an image slider you simply add Image element inside each slide or set a background image for Inner Row element. 

**Entrance animation**\
If there is an element inside Inner Row slide with entrance animation it will be triggered each time when slide becomes visible. Note that it will work only if you have one slide per view.

**Separate control**\
The slider can have separate navigation buttons. And you can do it simply by applying additional attributes. First of all, you need to add a CSS ID to a slider element so we can trigger it later. Then add buttons or any elements with link attribute. Then in a link attribute Onclick add 
```
pagexSlider.prev("SLIDER_ID")
```
 to trigger previous slide navigation and 
```
pagexSlider.next("SLIDER_ID")
``` 
for next slide navigation.
