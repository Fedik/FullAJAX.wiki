# Model2Blocks 

FLAX.Model2Blocks - update a several blocks at once. Allows to update the couple blocks at one request.

Simple Object that contain the info about what block need to update as follows:
```javascript
// Configuration
FLAX.Model2Blocks['Request-ID'] = {
 'markup-main':'Request-ID', // For update the main block
 'some-markup-one':'block-id-one', // For update the block with id="block-id-one"
 'some-markup-two':'block-id-two', // For update the block with id="block-id-two"
 // So one...
};
```
Answer should looks like next:
```html
<!-- :ax:markup-main:begin: //-->
HTML code of the main block
<!-- :ax:markup-main:end: //-->
 
Everything between these blocks will be ignored.
 
<!-- :ax:some-markup-one:begin: //-->
HTML code for the some block one
<!-- :ax:some-markup-one:end: //-->

Everything between these blocks will be ignored.
 
<!-- :ax:some-markup-two:begin: //-->
HTML code for the some block two
<!-- :ax:some-markup-two:end: //-->

Everything between these blocks will be ignored.
```
`'some-markup-one'` and `'some-markup-two'` - name of the blocks in the answer markup.
`'block-id-one'` and `'block-id-two'` - the ids of the blocks in the client side code.
 _Request-ID_ should be equal ID that used in FLAX.Filter, it a main block ID.

_Recommended use the same name for ID and for markup._

###How it works
After got answer from server FullAJAX will check whether Model2Blocks defined, if _YES_ then will try find the all blocks that defined and put each in the block that have ID equal to ID in Model2Blocks configuration.

###Example using
With the one main content:
```javascript
// Initialize filter
FLAX.Filter.add({url:'/', id:'content'});
// Model2Blocks
FLAX.Model2Blocks['content'] = {
 'content':'content',
 'menu':'menu',
 'left-block':'left-block'
}
```
Answer should looks like next
```html
<!-- :ax:content:begin: //-->
HTML code of the content
<!-- :ax:content:end: //-->
 
<!-- :ax:menu:begin: //-->
HTML code of the menu
<!-- :ax:menu:end: //-->
 
<!-- :ax:left-block:begin: //-->
HTML code of the left block
<!-- :ax:left-block:end: //-->
```