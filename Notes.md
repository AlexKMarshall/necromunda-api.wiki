# Things I've learned while building this:

## Stuff related to testing with MongoDB

* `_id` returned from MongoDB/Mongoose is an object, not a string (even though it looks like a string when you console.log it). So if you try to match it with Jest you'll get something unexpected. To get a string from it call `toString()` on it. Then you can use expect`(item._id.toString()).toEqual(expect.any(String))`
* The document returned from Mongoose find* operations is not a plain object, it has loads of extra properties, so it's probably best not to return that from a service, otherwise functions are going to have all sorts of access to mutate it, which could be bad. There are `.toJSON()` and `.toObject()` functions that can be called to convert them. Need to investigate more on this.

