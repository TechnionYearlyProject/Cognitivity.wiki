One of the main requirements of our customer was to create a very modular system, so it could be easily expanded in the future by other developers. To keep that requirement, we used the Angular framework for developing the Front-End. The Angular framework gives a very modular design of programming using its components. (Further reading can be done [here](https://github.com/TechnionYearlyProject/Cognitivity/wiki/Project-technologies---Overview)).

Another big issue was creating a modular system, so a new code could be injected in an effortless way. Suppose the manager wants to add a new type of question, as for now we support only 4 types of questions. In the future there could be a lot of types of question and it is should be possible to add new types in a very easy way. A guide for this purpose is described [here](https://github.com/TechnionYearlyProject/Cognitivity/wiki/How-to-add-a-new-type-of-question).

## Adding a New Question Type
Since a question which will be presented is a component, we need to create a new component for that question. Using Angular's CLI, we will create a new component. Open a terminal and change to the directory which the frontend is present.
In the terminal, write the following:

[[/images/add_new_component.PNG]]
where 'question-typenmae' is the name of your question type, and execute the command.
You should see the following output:

[[/images/add_new_component_output.PNG]]
That means that the component can be used by other components.

Later, you need to add to your component the following inputs:

[[/images/inputs.PNG]]

This will allow your question type to get the question data.

You need to add the following output:

[[/images/output.PNG]]
This will be used to emit a value whenever someone fills an answer. For example:

[[/images/answered_emit.PNG]]
You will need to emit a boolean value- `true` when user has filled/is filling an answer and `false` when he doesn't fill/isn't filling an answer. 

Also, you need to implement to functions inside your component: `returnAnswers()` and `buildAnswer():QuestionAnswer`.
The first function collects the answers from your component. This is up to you, depends on how you implemented the component. 
The second function builds the QuestionAnswer which will be stored in the database. 
It needs to be of this general form:

[[/images/build_answer.PNG]]

it is called in `question.component.ts` to store the answer.

To make a class for your own question type, you need to add a new interface in src/app/models/index.ts that extends Question interface. Also, add a value in TypeQuestion enum with a name of your desire, most preferred your question-type name.

Next, in quetion.component.html (located in src/app/components/test-page/question) add a call to your component directive in the following format:

`<app-question-typename *ngIf="question.type==n" [question]="question" [testId]="testId" (answered)="onAnswering($event)"></app-question-typename>`

where 'app-question-typename' is your question type name and 'n' is the number of the question type's value in the enum.

It is necessary that the number will be written because Angular can't read enums in `html` files.
