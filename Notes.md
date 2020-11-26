# Things I've learned while building this:

## Stuff related to testing with MongoDB

* `_id` returned from MongoDB/Mongoose is an object, not a string (even though it looks like a string when you console.log it). So if you try to match it with Jest you'll get something unexpected. To get a string from it call `toString()` on it. Then you can use expect`(item._id.toString()).toEqual(expect.any(String))`
* The document returned from Mongoose find* operations is not a plain object, it has loads of extra properties, so it's probably best not to return that from a service, otherwise functions are going to have all sorts of access to mutate it, which could be bad. There are `.toJSON()` and `.toObject()` functions that can be called to convert them. Need to investigate more on this.
* You can actually return mongoose documents with a .lean() specifier. This is great for `.find*()` operations. Not sure how to make this work yet with something that saves a new or existing document. 
* Connecting to a separate database for each test suite. You can use `process.env.JEST_WORKER_ID` to append a unique number to the end of your db connection string. That way each test will use its own database and not conflict with each other.

## GitHub actions

* Environment variables can be passed with a section in the actions script: 
```
env
  key1: value1
  key2: value2
```
* This is a bit of a pain though if you have lots of environment variables, so might be better to look into a way of setting this up in a common file to load from. And what about secrets?
* Secrets can be set up in the settings tab of the repo, though not sure how that should be managed locally
* Using a config file to load from environment variables is a pain if you want to modify them for e.g. testing. Say if you want to override `process.env.DATABASE_URI` with a `JEST_WORKER_ID` appended to it, so the databases are unique. So you use `dotenv.config()` to load up the initial value, then you override it. But dotenv only runs the first time, so it doesn't pick up the new value. If the code directly references `process.env` then that works. Doesn't feel right though
* Possible answer to the above - instead of the config file running `dotenv.config()` once at the beginning and then exporting constant values directly, expose them as functions that are called at run-time. Upside - we can change the environment variable after the process starts and anything that accesses it later will pick up the later version. Downside - we lose the initial start-up check that all variables are defined. Possible solution to that - validate all the defined fields in the config file have an initial value, but still expose the function version of it.
Change:
```
const validate = (variable: string) => {
  const value = process.env[variable];
  if (!value) {
    throw new Error(`Missing environment variable: ${variable}`);
  }
  return value;
};
```
to:
```
const validate = (variable: string) => {
  () => {
    const value = process.env[variable];
    if (!value) {
      throw new Error(`Missing environment variable: ${variable}`);
    }
    return value;
  }
};
```

* Local commits aren't showing up as signed, so check out https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/managing-commit-signature-verification

## Auth0

* How do you replicate an authenticated call to the backend without actually hitting the auth0 server? My guess would be to mock out the expressJwt middleware to either pass or fail. But, this middleware adds a user object to the express request, so how would that work? Maybe you could have a jest mock implementation that either succeeds (i.e it sets a value on `res` and calls `next()`) or fails (calls next with some error). It would be nicer if we can change the middleware to be pure functions somehow, then the middleware can be much more easily mocked out. Update: yes this works. There is also a package called mock-jwks for more advanced cases like testing valid/invalid tokens, but haven't figured out how that works yet. Would be useful to use this to test the authentication process once, and then the rest of the tests can just use the standard mock

