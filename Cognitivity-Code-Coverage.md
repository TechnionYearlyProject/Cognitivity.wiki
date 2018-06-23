In computer science, test coverage is a measure used to describe the degree to which the source code of a program is executed when a particular test suite runs.

In our project, only the backend is a client of code coverage, since the GUI is mainly tested by [UAT](https://github.com/TechnionYearlyProject/Cognitivity/wiki/Cognitivity-User-Acceptance-Testing-(UATs)).

And components in the backend that access the database are being automatically tested, but not code covered, since we want to be able to run these tests without the dependency of the database.

The project's Code Coverage platform can be found [here](https://codecov.io/gh/TechnionYearlyProject/Cognitivity).

***

### Notice!
In order to enable the codecov's plugin to work, you must comment out the parent tag from the pom.xml file:
![Parent tag commented out](images/parent_change.gif)