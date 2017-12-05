# Front-end -Angular 

Angular CLI is used to run unit tests as well as create code coverage reports. Code coverage reports allow us to see any parts of our code base that may not be properly tested by our unit tests.

To generate a coverage report run the following command in the root of your project:

ng test --code-coverage

Once the tests complete a new /coverage folder will appear in the project. This folder contains the index.html file, which contains a report with the source code and code coverage values.

