JIRA Time Logger employs [Jasmine](http://jasmine.github.io/2.0/introduction.html) for its unit testing.
This is used in conjunction with [Jasq](https://github.com/biril/jasq) for better [RequireJS](http://requirejs.org/) support.

Any pull request that adds logic but is not accompanied by tests will be rejected. Any PR that breaks any existing tests will be rejected.

## Coverage ##
This project does not attempt full test coverage. Things like setters and getters are rarely tested and things that can be tested visually such as DOM manipulation is also rarely tested.
What the tests do attempt to cover is the core logic of the application such as the timing functions.

## Running Tests ##
To run the tests open `tests/SpecRunner.html` in your browser. The tests should run automatically and Jasmine should show you the outcomes.

## Writing Tests ##
The spec files live in `tests/spec` and from there should follow the same path structure and naming as the file they are testing.
Once a new spec file has been written its path will need adding to `tests/main.js` (in the `require()` section at the bottom) in order for them to be run by `SpecRunner.html`.