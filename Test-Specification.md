This page contains information of all configuration items (keys) one could use to write a Hyrax-compliant test specification.

Here is the place where you could find:
* How to verify an assertion
* How to navigate between pages
* How to fill up a form
* How to obtain values of elements on a page 

### Structure
A test specification is in fact a JSON object. It contains information identifying the current test case, url of application to be tested, and the most important two: actions and assertions. Configuration is done through setting ```value``` on ```key``` provided by Hyrax OOTB.

### Keys
There are three types of keys. Let's denote them using below symbols.
* **TC** - Keys that can appear at the root of a test case;
* **AT** - Keys that can appear within each ```action```;
* **AA** - Keys that can appear within ```after``` object within ```action```;

Below is the list of all supported keys with symbols defined above indicating where the can be used.

##### testCaseName - **TC**
Type: `String`

Define name of a test case.

##### testCaseDescription - **TC**
Type: `String`

Description text for a test case.

##### url - **TC**
Type: `String`

Define the application URL. Need the full path including protocol (e.g. http/https).

##### signalOk - **TC**,**AA**
Type: `String`

Define the page element which should exist in the DOM tree in order to consider an action as 'completed successfully'. Value for this key should be a valid CSS3 selector. Basically, CasperJS will keep pulling for this page element until it exists in the current DOM tree.