Cognitivity is a web application, with a lot of users and clients, and a lot of user input.
The website communicates a lot of this input with a server side application, which enforces data assertions on this input.

Since this is the nature of the application, and since one of our main goals is to provide as much modularity for our website, and for it to be as generic as possible, the amount of input that can be inserted, passed to the backend for check, and maybe to the database and back to the site is enormous!

And as such, we must perform mass-testing on our application in order to make sure everything runs smoothly, and also with no bugs. Errors are of course expected, as in any other computer program that accepts user input, but should be handled correctly, and matching error messages should be presented back to the users. More on that later.

***

## What do our tests assert:
* First and foremost, we must make sure there are no bugs in the system - meaning, there could not be a case where our program crashes (either in the frontend or the backend).
* Secondly, we want to handle errors, debugs, and infos, meaning if there is an error, we want to present a message to the user. The same with an info message that a certain, albeit okay, event has occurred.
* Finally, sometimes an application may work just fine, and return results as expected, but the efficiency of that application is very bad. For example, maybe a request takes too long, or an algorithm seems to be not as efficient as it can be. These tests will show us just that and give clues on how to fix them.

***

## How to create UATs:
In software development, user acceptance testing (UAT), is a phase of software development in which the software is tested in the "real world" by the intended audience. In out case, it is also tested by the team members and team friends, in order to emulate real world clients and users.

The users should expect the system to function as if it is perfect, and so, could expect some functionality to be ready when going over some of the features of the application.

This exactly defined the UATs run by the team, since we just go over the different capabilities each different type of user has, and see whether there are missing functionalities (bugs, errors, infos, efficiency and so on).

In order to create a UAT, thats exactly what you should do! Apply "real world" observer eyes and search for these kind of problems.

When finding a problem, issue or a bug, alert the team of developers (and maybe yourself) by opening an issue on GitHub for it to be addressed and fixed.

***


### About bugs, and how to fix them:
These tests should find a bug in the system. A bug could be an action of submitting an answer (or any user input), when side effects should take place, but none do. Its a bug since we expect something to happen, and nothing does. 

The reason for such things could be the crashing of some component in the application, may be some commented out, or unreachable code that just does doesn't run, and more.

Fixing bugs can be tiring since most of the times, you dont know where its coming from. And still, you know to focus on a specific feature, and can debug this by adding the proper debug logging messages. This could tell you whether some code runs or not, and with that information, hopefully, you will be able to fix the bug.

***

### About errors, debugs and infos and how to handle them:
These tests usually are more easy to fix, since, as a "real world" user, you should expect something to happen which doesn't, but something else, which is maybe ugly, and not "user friendly", does. Examples for some of these errors:
* An exception is passed from the backend to the frontend because of bad user input, and the frontend doesn't handle it properly - shows the exception message, which clutters the screen.
* A button is clicked and no "Okay" message is shown to the user, so they dont know whether what they just did had an effect.

In order to handle these kind of errors, we should just add the functionality that seemed missing while performing the test.
* If there was an error, show a matching, friendly error message to the user.
* If there was an action without an info message, add the info message when the event occurs.

***

### About efficiency issues and how to find them, and how to solve them:
These tests usually refer to the subject of performance. Sometimes the application performs poorly (usually in the background), and sometimes, the user has no feedback on whats happening "behind the scene".

In order to fix them, there are two options:
1. Maybe its a case of an inefficient algorithm which can be changed to improve the efficiency. In this case, the fix is purely in the actual alg' code.
2. Maybe the application just takes time for some background process (request to/from the database), and the user has no concept of whats going on. The fix for this can be either of two options, sometimes together:
* Add a "please wait" message to appear while the process takes place.
* Move to a different window before performing the long task, to reduce the uncertainty of the user (let them know that something happened).