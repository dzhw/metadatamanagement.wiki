> **Archiviert / Archived (2026-12):** The Robot Framework E2E tests have not been maintained since December 2021. The nightly workflow (`.github/workflows/nightly-e2e-tests.yml`) runs only when started manually and still uses the retired `ubuntu-18.04` runner, so it will most likely fail. This page is kept for reference only; see [[CI Pipeline|CI-Pipeline]] for the current test setup.

# Introduction
We use Robot Framework as a tool to test the web app. The test object was the [dev stage](https://dev.metadata.fdz.dzhw.eu/).
The tests are located in `src/test/robotframework` (there is no README there; see [Set up and run Tests](#set-up-and-run-tests) below).

# Browser
The tests were run on Sauce Labs (if `USE_SAUCELABS` is set) or in a local Chrome/Firefox.

# Tags
[Tags](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#test-case-tags) are used to define when and by which browser they are executed.

Used tags (the tests were never run on every commit; they were part of the nightly workflow):
- publicuser, dataprovider, publisher
Select the test suites for the respective user role.
- chromeonly
Tests which only run in Chrome.
- firefoxonly / localonly
Excluded in the workflow filters, but no test currently uses them.
- noslowpoke
Tests which would take too much time in slow browsers.

# Dependencies
Several tests do not work on their own and depend on several conditions which the testing environment must meet.
The common setup process checks if the needed projects (not the concepts) exist.

- Public user tests all need the project `gra2005` with all the content the graduate panel of 2005 comprises.
- Tests which create surveys require the project `robotproject` (without "s" between "robot" and "project"). The project itself must not contain anything.
- The following survey edit tests require the `fileuploadproject`: upload_file, check_versioning and check_attachment_versioning. The project needs to contain a survey which is validly filled with every necessary input. Additionaly it has to have exactly one attachment.
- Also needed are the following projects and datasets:
    - the complete `cmp2014` project
    - `testanalysispackage`
    - `robotprojectrelease4[BROWSERNAME]` 
    - `robotproject4[BROWSERNAME]`
    - `conceptproject[BROWSERNAME]`
    - concept `Roll Back Concept [BROWSER] De` with one previous version with the title "Roll Back Concept [BROWSER] De_Rollback"
    - concept `Referenced Concept [BROWSER] De`, which needs to be referenced in at least one instrument

## Temporary test projects
Some tests create test projects that are deleted after execution. Before running the tests there must be no projects with the following names:
- `temprobotcheckaccess[BROWSERNAME]`
- `temprobotassignroles[BROWSERNAME]`
- `temprobotdeleteroles[BROWSERNAME]`
- `atemprobotcheckicons[BROWSERNAME]` (needs an `a` at the beginning because of sorting)
- `tempdatapackage[BROWSERNAME]`
- `tempanalysis[BROWSERNAME]`

# Keyword libraries
The following libraries are used:
- [BuiltIn](http://robotframework.org/robotframework/latest/libraries/BuiltIn.html)
- [String](http://robotframework.org/robotframework/latest/libraries/String.html)
- [SeleniumLibrary](https://robotframework.org/SeleniumLibrary/) (3.2.0)
- [AngularJSLibrary](https://github.com/Selenium2Library/robotframework-angularjs)
- [RequestsLibrary](https://github.com/MarketSquare/robotframework-requests)

# Special Keywords
There are several keywords that we built and use differently than the standard keywords.

- Click Element Through Tooltips</br>
Firefox had several problems with tooltips as it can't execute properly the keywords Mouse Over and Focus, so there was no possible way to get a tooltip to vanish and make the hidden button available. So a JavaScript-code was written, which is executed. We use them also in Chrome and Edge due to the speed of the keyword in comparison with the standard way.

# Set up and run Tests

1. Install python and pip:
```sudo apt get update```
```sudo apt install python3```
```sudo apt install python3-pip```

2. Install ChromeDriver:
Download [https://chromedriver.chromium.org/](https://chromedriver.chromium.org/) 	and extract it to  ```.local/bin```  in your home directory.

3. Execute the ```setup.sh``` file in the directory ```src/test/robotframework``` to install the necessary packages.

4. Start the tests from the command-line with:
 ```robot -P ./src/test/robotframework/libs -d target/test/robotframework/logs/chrome -v BROWSER:chrome --include publicuserNOTfirefoxonlyNOTlocalonly ./src/test/robotframework```

5. You can find more test configuration examples in the [github workflow defnition file](https://github.com/dzhw/metadatamanagement/blob/development/.github/workflows/nightly-e2e-tests.yml)

6. Useful Parameter
* ```-t``` Select tests by name or by long name. Name is case and space insensitive. E.g. ```-t CreateAnalysisPackage```
* ```-s``` Select test suits by name or by long name. Name is case and space insensitive. E.g. ```-s analysispackagemanagement```
* ```-X``` Exit on failure

# Useful links
[Installing Python 3 on Linux](https://docs.python-guide.org/starting/install3/linux/)

Robot Framework information every tester should read:
- [Robot Framework User Guide](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)
- [Good Robot Framework Writing](https://github.com/robotframework/HowToWriteGoodTestCases/blob/master/HowToWriteGoodTestCases.rst)
- [Intellibot Wiki](https://github.com/millennialmedia/intellibot/wiki)
- [What editor for Robot Framework](http://laurent.bristiel.com/what-editor-for-robot-framework-test-cases/)
- [Run Tests in Pycharm](https://stackoverflow.com/questions/27256070/running-tests-on-pycharm-using-robot-framework)
- [Configuring Python Interpreter](https://stackoverflow.com/questions/27256070/running-tests-on-pycharm-using-robot-framework)
