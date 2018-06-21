Like every other large system, Cognitivity is also a testable environment, and is tested fully using automated tools to increase the certainty that the logic is correct, and the implementation is full.

As stated in previous sections, The backend of our system is written in Java, which provides very simple tools for testing, as we will soon reveal.

The components being tested automatically:
* The Controllers.
* The Data Transfer Objects.
* The Logic of the Services.
* The Database Access Object.
* Integration tests of all of the above.

***

### Controller Unit Testing:
The controller units are the first layer component of the service the backend provides its clients.

Because of that, there are two things we want to test:
* The first layer it receiving the data passed to it correctly, using the correct HTTP messages.
* The first layer delegates the controller calls to calls to service classes methods, handling the rest of the logic.

These two were achieved using MVCMocks (for the first part), emulating an HTTP request being received by the spring boot framework and passed on to out controller classes.

Also, by using the mocking framework Mockito, we verified the second requirement, by mocking the second (service) layer of the application.

### Service Unit Testing
This layer is called by the controller layer. We wanted to make sure that the logic of the services that was offered is doing its job right. Since this is the business logic, this is imperative, and it holds most of the code for that.

In a similar way to the first layer, this second layer was tested by mocking the third and bottom layer of the data access objects, and making sure the results of the service methods were as expected.

### Data Access Objects (DAO) Testing
These objects are the third and final layer of the application's logic. They represent the [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) mapping between the database's tables (represented in software by the Data Entities and Data Transfer Objects) and Java objects.

It is extremely important to test these classes since we want to make absolutely sure that the SQL and Database access queries are executed correctly, and provide exactly what we want them to.

And so, in order to test these classes, no mocks took part, and the data access was managed between the program and a local live mysql database (either by using the actual [software](https://www.mysql.com/) or by using a wrapper [docker client](https://www.docker.com/)). Guide for using docker for the testing: []().

### Data Transfer Objects

### Integration Testing

### References
* [Unit Testing](https://en.wikipedia.org/wiki/Unit_testing)
* [Integration Testing](https://en.wikipedia.org/wiki/Integration_testing)
* [JUnit](https://junit.org/junit4/)
* [Mockito](http://site.mockito.org/)
* [Spring Boot Testing](https://spring.io/guides/gs/testing-web/)