Like every other large system, Cognitivity is also a testable environment, and is tested fully using automated tools to increase the certainty that the logic is correct, and the implementation is full.

As stated in previous sections, The backend of our system is written in Java, which provides very simple tools for testing, as we will soon reveal.

The components being tested automatically:
* The Controllers.
* The Data object.
* The Logic of the Services.
* Integration tests of all of the above.

***

### Controller Testing:
The controller units are the first layer component of the service the backend provides its clients.

Because of that, there are two things we want to test:

* 