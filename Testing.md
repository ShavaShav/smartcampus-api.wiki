We use [chai](https://www.npmjs.com/package/chai), [mocha](https://www.npmjs.com/package/mocha), and [supertest](https://www.npmjs.com/package/supertest) to write our automated BDD tests. Tests exercise the api endpoints and actual database code.

# Running tests

We use a script to call `mocha`. To run all tests, execute:
```
npm test
```

To run tests, and produce a code coverage report:
```
npm run coverage
```

# Writing tests

See [chai docs](https://www.chaijs.com/) and [mocha docs](https://mochajs.org/) for documentation on writing JSON Api tests.