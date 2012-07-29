# Model2Blocks 

FLAX.Model2Blocks - update a several blocks at once. Allows to update the couple block at one request.

Simple Object that contain the info about what block need to update as follows:
```javascript
FLAX.Model2Blocks['Request-ID'] = {
 'block-m-left':'left',
 'block-content':'all'
};
```