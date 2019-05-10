Pagex has several `onclick` actions to help you built complex layouts. You can add `onclick` function for any element with Link parameter, like button, heading and etc. You need to provide a Pagex function and pass some params to make magic happen. Here we have: 

* `selector` is a string and must be provided inside quotes, selector is valid CSS selector like `#mybutton` or `.secondheading` or `[data-id="p63d11"]`. The selector must be set manually to the original element which you want to control outside its wrapper. You can set additional CSS Class or ID via Advanced Tab of any element.
* `index` is a number where you want to go. For example, if index `4` is provided for slider element it will be slide to slide number 4.

## Tabs
You can switch tabs outside of the element container.

`pagexTabs.goto('selector', index)`

When the tab is switch by separate `onclick` action, a special CSS class `tab-TABS_ELEMENT_ID-active` will be added to a trigger element so you could style it separately for the active and nonactive state.


## Slider
For slider element `selector` also can be set as string `'next'` and `'prev'` to slide element back and forse.

`pagexSlider.goto('selector', index)`

## Modal Window
If you have several buttons on a page which all call the same modal window no need to clone the content of modal and make each button work as a trigger. Simply add `onclick` for all other buttons like this.

`pagexModal.open('selector')`