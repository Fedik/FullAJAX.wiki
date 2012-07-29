# Model2Blocks 

FLAX.Model2Blocks - update a several blocks at once. Allows to update the couple blocks at one request.

Simple Object that contain the info about what block need to update as follows:
Configuration:
```javascript
FLAX.Model2Blocks['Request-ID'] = {
 'markup-main':'Request-ID', // For update the main block
 'some-markup-one':'block-id-one', // For update the block with id="block-id-one"
 'some-markup-two':'block-id-two', // For update the block with id="block-id-two"
 // So one...
};
```
`'some-markup-one'` and `'some-markup-two'` - name of the blocks in the answer markup.
`'block-id-one'` and `'block-id-two'` - the ids of the blocks in the client side code.
_Request-ID_ should be equal ID that used in FLAX.Filter, it a main block ID.