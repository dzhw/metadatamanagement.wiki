# Introduction
We use Robot Framework as a tool to test the metadatamanagement. Currently the test object is the dev-system https://metadatamanagement-dev.cfapps.io/

# Browser
The web application is tested in the following browsers:
- Chrome
- Mozilla Firefox
- Internet Explorer 11
- Microsoft Edge

# Tags
Tags are used to define when and by which browser they are executed.

Used tags:
- smoketest</br>
Tests, which are short and follow important workflows. Used in tests which are run everytime a commit is done.
- chromeonly</br>
Tests, which are longer, but still follow important workflows. Used only in chrome tests which are run everytime a commit is done.
- long</br>
Tests, which are very long, but follow important workflows. Used only in Chrome, Edge and Firefox (IE not able to edit studies or surveys) and not in regular tests after every commit-
- noslowpoke</br>
Tests, which are part of the smoketests, but would take too much time in [slowpoke](http://i0.kym-cdn.com/entries/icons/original/000/000/128/slowpoke.jpg) browsers IE and edge. 

# Dependencies
Several tests do not work on their own and depend on several conditions which the metadatamanagement must meet.

- Public user tests all need the project gra2005 with all the content the graduate panel of 2005 comprises.
- Data driven create survey test requires the project robotproject (without "s" between "robot" and "project"). The project itself does not need to contain anything.
- Survey edit tests upload_file, check_versioning and check_attachment_versioning all require the fileuploadproject. The project needs to contain a survey which is validly filled with every necessary input. Additionaly it has to have exactly one attachment.

# Special Keywords
There are several keywords that we built and use differently than the standard keywords.

- Click Element Through Tooltips</br>
Firefox had several problems with tooltips as it can't execute properly the keywords Mouse Over and Focus, so there was no possible way to get a tooltip to vanish and make the hidden button available. So a JavaScript-code was written, which is executed. We use them also in Chrome and Edge due to the speed of the keyword in comparison with the standard way.