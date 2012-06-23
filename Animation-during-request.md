#Animation during request

When performing AJAX request is useful somehow inform the user about it. For it you can show the image with animation. For this in the FullAJAX library is available option _loader_. Example:
```javascript
FLAX.Filter.add({url:'/', loader:'myloader', id:'forFullAjax'});
```
Add image in the page template:
```html
<img id="myloader" src="path/to/image/ajax-loader.gif" alt="Loading..."></img>
```
```css
#myloader {
  position: absolute; 
  top: 50%; 
  left: 50%; 
  display: none; 
}
```