####Unfinished section

The project contains an ant makefile in the root directory.
The makefile contains targets: _build, clean, make, build-with-tests, tests_

**make:**
Calls _build_ target to create java class files then proceeds to create standalone executable java binary file (.jar). This executable is then located in the /build directory.

**tests:**
Call _build-with-tests_ target to create all needed java class files. Then executes all tests in the project and creates html report. This report is located in the /build/junit-report/html directory. The index page is called index.html.
**NOTE:** this target requires ant-optional to be installed (apt-get install ant-optional).

**clean:**
Removes /build directory located in the root directory. Each target generates files only to this one directory.

**build:**
Generates a java class files from sources excluding tests. These files will be located in /build directory which is automatically created in the root directory if it doesn't exist already.

**build-with-tests:**
Generates a java class files from sources including tests. These files will be located in /build directory which is automatically created in the root directory if it doesn't exist already.