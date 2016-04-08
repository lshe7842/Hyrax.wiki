This page contains information of all configuration items (keys) one could use to write a Hyrax-compliant test specification.

Here is the place where you could find:
* How to verify an assertion
* How to navigate between pages
* How to fill up a form
* How to obtain values of elements on a page 

### Structure
A test specification is in fact a JSON object. It contains information identifying the current test case, url of application to be tested, and the most important two: actions and assertions. Configuration is done through setting ```value``` on ```key``` provided by Hyrax OOTB.

### Common keys
Keys listed here are applicable for both ```test case``` and ```action```.

##### 

### Test case specific keys
Keys listed here are ONLY applicable for test case such that they should ONLY appear at the root level of each test case. Setting these keys within ```action``` will not have any effects.

##### testCaseName
Type: `String`

Define name of a test case.

##### testCaseDescription
Type: `String`

Description text for a test case.

##### url
Type: `String`

Define the application URL. Need the full path including protocol (e.g. http/https).

### Action specific keys