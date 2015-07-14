## Testing context
Mesto has been developed in Test Driven. There are tests basically for every Controller and Service. We have used Karma to make all unit test. It a good choice because it comes with Jasmine framework and Istanbul to have code coverage, and configuration are easy. To run it, it must be installed. All test must be found in ./test/unit. The config file that launch all test is here : ./test.

Also, Mesto has completed scenario of end-2-end user. AngularJS is compatible with Protractor. Protractor do the translation between Selenuim server and AngularJS. All test must be found in ./test/e2e. The config file that launch all test is here : ./test.

## Install procedure.
First of all you must download and install Node.js to be able to install anything else. https://nodejs.org/

### Karma installation
Follow these step to install Karma : https://www.credera.com/blog/technology-insights/open-source-technology-insights/testing-angularjs-part-1-setting-unit-testing-karma/

You could also look at Karma web site: http://karma-runner.github.io/0.12/index.html

It is a good thing to look at. You will find all information that is needed to install it, use it, develop with it.

Karma used Istanbul to make code coverage. The config file is already configure to launch code coverage.

### Protractor installation
Read: http://angular.github.io/protractor/#/tutorial and follow tutorial. That will give you information about how you manage these test and launch it in command line. 

## Launch test
Karma unit testing will be launched with a command line. First, open a command line to the repo base. Use command line: karma start .\MESTO\MESTO_WEB_APP\test\karma-conf.js --single-run

Protractor engine must run before executing test. On a first command line at repo base and hit : webdriver-manager start 
On a second command line, launch test with : protractor .\MESTO\MESTO_WEB_APP\test\protractor-conf.js

### Code coverage
After Karma has run all unit test, Istanbul has made his work behind the scenes. On a browser, you can hit [path installed]/MESTO/MESTO_WEB_APP/coverage/PhantomJS%201.9.8%20(Windows%207)/js/index.html. You will see coverage.

