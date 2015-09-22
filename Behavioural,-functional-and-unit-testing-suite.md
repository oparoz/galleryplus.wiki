## Intro

Automated testing is really needed in some key areas as it's not possible to understand all the repercussions a simple change can have. It can also help detect changes in `core`.

There is a lot of documentation on the Internet about the whys and the hows. This is just a short summary of how we think it should work in this project.

### Unit testing

|       **Speed**       | **Coverage** 	|
|:---------------------:|:------------:	|
| :sunny::sunny::sunny: |       ✔      	|

Tests each method in isolation by mocking and stubbing the objects, scalars, arrays it uses

* 100% coverage is not necessary as the [law of diminishing returns](https://en.wikipedia.org/wiki/Diminishing_returns) does apply here
* Private and static methods **are testable** if needed, just use the right tool for the job

### Integration testing

|       **Speed**       | **Coverage** 	|
|:---------------------:|:------------:	|
| :sunny::sunny:	|       ✔      	|

Tests components together, especially the interaction with `core` components

* Key components which interact with ownCloud's public API should be tested. Things like Environment, Preview and FilesService
* Any method which involves a lot of mocking should be part of an integration test to try and cover many cases without spending too much time writing the test

### API testing

|       **Speed**       | **Coverage** 	|
|:---------------------:|:------------:	|
| :sunny:		|       ✔      	|

It's a good way to make sure the response the frontend gets are in line with what's happening in the backend. 

* Tests the controllers and the services they use.
* Validates status codes, error messages, content-type, etc.
* Makes sure the published REST APIs always works

### Acceptance testing

|       **Speed**      	| **Coverage** 	|
|:---------------------:|:------------:	|
|:cloud: 		|       ✘      	|

This is to make sure that the user interface behaves as expected. It's really easy to silently break something in Javascript per example and by automating the detection of elements and using the interface as a user, we can make sure we don't let down users by shipping a broken product.

* Can take screenshots of the entire journey
* Can be cross-browser tested

## Documentation

* [Writing unit tests for PHPUnit](https://phpunit.de/manual/current/en/writing-tests-for-phpunit.html)
* [Writing unit tests for Codeception](http://codeception.com/docs/05-UnitTests) (if you want to use the BDD style syntax)
* [Testing web services using Codeception](http://codeception.com/docs/10-WebServices)

## Testing the Gallery+ app

https://github.com/interfasys/galleryplus/blob/master/tests/README.MD

## Reports

* [PHP Coverage report](https://interfasys.github.io/galleryplus/)
