## Intro

Automated testing is really needed in some key areas as it's not possible to understand all the repercussions a simple change can have. It can also help detect changes in `core`.

There is a lot of documentation on the Internet about the whys and the hows. This is just a short summary of how we think it should work in this project.

### Unit testing

Tests each method in isolation by mocking the objects, scalars, arrays it uses

* 100% coverage is not necessary as the [law of diminishing returns](https://en.wikipedia.org/wiki/Diminishing_returns) does apply here
* It is sometimes ridiculous to unit test some methods as there is so much mocking involved that you can just make the test pass without adding any value
* Private and static methods **are testable** if needed, just use the right tool for the job

### Integration testing

Tests components together, especially the interaction with `core` components

* Key components which interact with ownCloud's public API should be tested. Things like Environment, Preview and FilesService
* Any method which involves a lot of mocking should be part of an integration test to try and cover many cases without spending too much time writing the test

### API testing

Tests the controllers and the services they use. It's a good way to make sure the response the frontend gets are in line with what's happening in the backend. Proper status codes, error messages, content-type, etc.

### Acceptance testing

This is to make sure that the user interface behaves as expected. It's really easy to silently break something in Javascript per example and by automating the detection of elements and using the interface as a user, we can make we don't let down users by shipping a broken product.

## Tools

I find [Codeception](http://codeception.com/) easy to use and it makes it possible to use a single tool for Behavioural, Functional and Unit testing.
If you're a PHPUnit veteran, don't fret! You can write unit tests using the syntax you love and they will be executed just fine.

### Running tests

### Install Codeception

`wget http://codeception.com/codecept.phar .`

That's it. You can now run commands like this

`php codecept.phar -- version`

Refer to the [quick guide](http://codeception.com/quickstart) if you need more information.

## Documentation

* [Writing Unit Tests for PHPUnit](https://phpunit.de/manual/current/en/writing-tests-for-phpunit.html)
* [Writing Unit Tests for Codeception](http://codeception.com/docs/05-UnitTests) (if you want to use the BDD style syntax)

## Reports

* [PHP Coverage report](https://interfasys.github.io/galleryplus/)