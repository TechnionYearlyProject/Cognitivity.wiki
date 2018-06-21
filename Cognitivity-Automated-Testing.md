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

And so, in order to test these classes, no mocks took part, and the data access was managed between the program and a local live mysql database (either by using the actual [software](https://www.mysql.com/) or by using a wrapper [docker client](https://www.docker.com/)). Guide for using docker for the testing: [here](https://github.com/TechnionYearlyProject/Cognitivity/wiki/Cognitivity-Testing---Using-Docker).

### Data Transfer Objects
These objects, along with entity object represent the structure of the data in the database, and the data that is being transfered to the fronend client (website).

The tests for these classes are very shallow, but they test that the simple logic and structure is defined as it should be.

### Integration Testing
Integration testing is extremely important because tests of this type assert that the entire backend system works from top to bottom, without any mocks.

As stated before, the layers for the backend are: Controller->Service->DAO->Database.

And so, a common, generic test of this type would be:
* Create or mock an HTTP (GET/POST) request for the application.
* This request will go through the layers and have an effect on the data in the database, or the log file, and so on.
* The test will then use more requests to make sure that the data in the database was updated according to the last request.
* Clean the environment and the database for the next tests.

For example: an actual test method from an integration test class.

`
In CognitiviteTestResourceIntegrationTest.java;


@Test

public void testSaveCognitiveTestWithoutQuestionsAndBlocks() throws Exception {

        // In order to save test, must save manager first.
        manager = createTestManager(1L, "email6");
        long managerId = saveTestManager(manager, objectMapper, testManagerMvc);

        TestWrapper testWrapper = createCognitiveTestWrapper(false, managerId);
        // Calling saveCognitiveTest. This should save it in the database.
        String testId = String.valueOf(gson.fromJson(
                cognitiveTestMvc.perform(post("/tests/saveCognitiveTest")
                        .contentType(TestUtil.APPLICATION_JSON_UTF8)
                        .content(objectMapper.writeValueAsBytes(testWrapper)))
                        .andExpect(status().isOk())
                        .andReturn().getResponse().getContentAsString(),
                TestWrapper.class).getId());

        // Test is saved. Try find it in the database...
        cognitiveTestMvc.perform((get("/tests/findTestsForTestManagerWithoutQuestions"))
                .param("managerId", String.valueOf(managerId)))
                .andExpect(status().isOk())
                .andExpect(content().contentType(TestUtil.APPLICATION_JSON_UTF8))
                .andExpect(jsonPath("$[0].id", is(Integer.valueOf(testId))))
                .andExpect(jsonPath("$[0].name", is("test")))
                .andExpect(jsonPath("$[0].numberOfQuestions", is(2)))
                .andExpect(jsonPath("$[0].notes", is("notes")))
                .andExpect(jsonPath("$[0].project", is("project")));

        // Finally delete the test
        cognitiveTestMvc.perform(delete("/tests/deleteCognitiveTest")
                .param("testId", testId))
                .andExpect(status().isOk());

        // Deleting test manager
        deleteTestManager(String.valueOf(managerId), objectMapper, testManagerMvc);
    }`


### References
* [Unit Testing](https://en.wikipedia.org/wiki/Unit_testing)
* [Integration Testing](https://en.wikipedia.org/wiki/Integration_testing)
* [JUnit](https://junit.org/junit4/)
* [Mockito](http://site.mockito.org/)
* [Spring Boot Testing](https://spring.io/guides/gs/testing-web/)