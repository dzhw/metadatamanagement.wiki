# Introduction
We use Robot Framework as a tool to test the web app. Currently the test object is the [dev stage](https://metadatamanagement-dev.cfapps.io/).

# Browser
The web app is tested in the following browsers:

[![Sauce Build Matrix](https://saucelabs.com/browser-matrix/rreitmann.svg)](https://saucelabs.com/u/rreitmann)

# Tags
Tags are used to define when and by which browser they are executed.

Used tags:
- smoketest
Tests, which are short and follow important workflows. Used in tests which are run everytime a commit is done.
- chromeonly
Tests, which are longer, but still follow important workflows. Used only in chrome tests which are run everytime a commit is done.

- noslowpoke
Tests, which are part of the smoketests, but would take too much time in <img src="http://i0.kym-cdn.com/entries/icons/original/000/000/128/slowpoke.jpg" width="10%"> browsers IE and edge.

# Dependencies
Several tests do not work on their own and depend on several conditions which the metadatamanagement must meet.

- Public user tests all need the project gra2005 with all the content the graduate panel of 2005 comprises.
- Tests which create surveys require the project robotproject (without "s" between "robot" and "project"). The project itself must not contain anything.
- The following survey edit tests require the fileuploadproject: upload_file, check_versioning and check_attachment_versioning. The project needs to contain a survey which is validly filled with every necessary input. Additionaly it has to have exactly one attachment.

# Special Keywords
There are several keywords that we built and use differently than the standard keywords.

- Click Element Through Tooltips</br>
Firefox had several problems with tooltips as it can't execute properly the keywords Mouse Over and Focus, so there was no possible way to get a tooltip to vanish and make the hidden button available. So a JavaScript-code was written, which is executed. We use them also in Chrome and Edge due to the speed of the keyword in comparison with the standard way.
