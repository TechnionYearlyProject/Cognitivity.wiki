Here we will describe the main workflow for the test manager.

## Main Window
[[images/manager_workflow_1.PNG]]

This window will be shown when the user has logged in, and he has no tests in his possesion.
To create a test, he will need to press the `here` button, which will begin the process of test creation.

## Creating a New Test
[[images/manager_workflow_2.PNG]]

In this page a new test will be created.
1. `Go to dashboard` button- will cancel the creation and go back to the test list.
2. Identifiers of the test:
>  * title - the name of the test
>  * project name - a name for a test group to which the test will belong (used for filtering, will be explained later)
>  * notes - a text describing the test's purpose.

3. Adding a new block
4. Importing a block
5. Uploading a test from a file
6. Saving the test to database

## Adding a new block
[[images/manager_workflow_3.PNG]]

After pressing `create new block`, the app will generate a new component, called 'block'. In this picture, two blocks are shown.
1. `Delete block` will delete the block.
2. pressing the 'up arrow' will move the block to a higher position (will switch with the block above it) or will do nothing if the block is first.
3. pressing the 'down arrow' will move the block to a lower position (will switch with the block below it) or will do nothing if the block is last.
4. Tag - is used to find blocks which we want to import when creating a new test. For example, if a block consists of animal related questions, the manager can add "Animals" tag to the block. Upon creating a new test, if it is desired to have the same animal related block, the manager can easily find it with the tag.
5. Expanding and collapsing a block - pressing it will expand or collapse the question list inside it, explained later in Block Structure 

[[images/manager_workflow_3.1.PNG]]
## Adding a new question

Inside a block, the manager wil press the `create new question` button. It will open the following window:
[[images/manager_workflow_4.PNG]]

This window is used to enter properties for a question.
1. Question text - What the manager wants to ask.
2. Distractions - The manager can add a time distraction ( Timer that shows remaining time for the question - number of seconds in the picture) and an image distraction (will be described later)
3. Question Types - Types of questions we support, or other developers added.
4. Submit question - Adding it to the question list inside a block

The manager can also toggle randomization of a block - this means the questions will be in randomized order or not

[[images/manager_workflow_28.png]]

[[images/manager_workflow_29.png]]

### Question types
[[images/manager_workflow_5.PNG]]
> Before we explain the different types, when a type was chosen, a new drop down list will appear.
> This list eight different positions for the question text position:
>
>[[images/manager_workflow_6.PNG]]
>
> These positions are relative to the answer position. For example, if we choose `upper right` the question will be in the upper right corner in the question space. If we choose `bottom middle`, the question text will be right below the answer position.
> It is valid for every type of question except for drill down.

We currently support four types of questions:
1. Open text question

It has the most simple configuration - the manager can add a correct answer for it, and it's optional.
[[images/manager_workflow_7.PNG]]

And the question will render to:

[[images/manager_workflow_15.PNG]]

(The question is an example, input by the manager)

2. Rate question:

This question type will have a list of numbers from 1 to n (n is the input by the manager, can be at most 15).
[[images/manager_workflow_16.PNG]]

Using `+` and `-` to increase or decrease the number n.

And the question will render to (if we give n=9):

[[images/manager_workflow_16.1.PNG]]

3. Multiple choice question:

This types gives a set of answers to the subject. Answers can be arranged in three ways:
[[images/manager_workflow_8.PNG]]

In horizontal and vertical arrangement, answers configuration is identical, but in matrix is different.
Configuring a non-matrix answer is as follows:

[[images/manager_workflow_9.PNG]]

1. Choosing a correct answer (optional)
2. Moving answers up (like blocks)
3. Moving answers down (like blocks)
4. Deleting an answer
5. Editing an answer
6. Adding a new answer

Configuring a matrix answer is as follows:

Can be a 2x2:
[[images/manager_workflow_13.PNG]]

Or 3x3:
[[images/manager_workflow_14.PNG]]

A horizontal multichoice question will look like this:

[[images/manager_workflow_11.PNG]]

A vertical multichoice question will look like this:

[[images/manager_workflow_12.PNG]]

a matrix 2x2 question will look like this:

[[images/manager_workflow_13.1.PNG]]

a matrix 3x3 question will look like this:

[[images/manager_workflow_14.1.PNG]]

4. Drill down question:

This question is like a multichoice - you can select only one answer, but an answer may contain a sub question which is a multichoice.

It is configured as follows:

[[images/manager_workflow_17.1.PNG]]

Here you add new answers. They will appear in the drop down list above the text box. Suppose we added two answers, 'yes' and 'no'.

We can see them if we expand the drop down list:

[[images/manager_workflow_17.2.PNG]]

When we press an answer, it will show the following:

[[images/manager_workflow_17.3.PNG]]

marking an answer as correct, moving it up or down, deleting and editing is the same as multichoice. When we press `Add Secondary Question` the following will appear:

[[images/manager_workflow_17.4.PNG]]

It is **exactly** like adding a multiple choice answers:

[[images/manager_workflow_17.5.PNG]]

but will render it as a drop down list

[[images/manager_workflow_17.7.PNG]]

[[images/manager_workflow_17.8.PNG]]

Then, one can edit the secondary question by pressing `View Secondary Question`.

How it looks to the subject:

[[images/manager_workflow_17.9.png]]

[[images/manager_workflow_17.10.png]]

### Adding an image distraction 
When finishing to add a question, the question list inside a block will contain components like this:

[[images/manager_workflow_10.PNG]]

1. Moving question up (like a block)
2. Moving question down (like a block)
3. View the question, as how the subject will see it
4. Delete the question
5. Edit the question - will open a dialog identical to creating a question, just with the properties of the question.
6. Uploading a distraction image - With this feature we can upload a picture to be shown with the question.
In order to upload an image, just press the `Upload distraction image`, and the following dialog will pop up:

[[images/manager_workflow_18.png]]

Just choose a file from your computer and click `Upload Image`.

## Importing a block
Most of the time we will have existing blocks which we would like to modify. For that, we have the "Import Block" feature.
We can select from any test a block we would like to use, then load it to our new test.

When we press the `Import block` button, the following dialog will appear:
[[images/manager_workflow_19.png]]

This will show the list of tests that the current manager has created. When we press on a test, it will load the list of blocks:

[[images/manager_workflow_20.png]]

When we press on a block, it will load it to the new test, just like when creating a new block, but with questions inside it.

## Uploading a test

When we press `Upload a test` button, the following dialog will appear:

[[images/manager_workflow_27.png]]

There, we will upload a `.json` file. An example for one can be found [here](https://github.com/TechnionYearlyProject/Cognitivity/blob/master/code/src/test/resources/test1.json)

# Controlling the test list:
After we created a test and submitted it, 
[[images/manager_workflow_22.png]]

1. Delete a test
2. Preview a test
3. Edit a test - same as creating a test, but loads the page with existing data of the test.
4. Copying a test
5. Viewing Results
6. Sending links of the test to subjects for answering.

## Preview a test

This feature will help the manager to view how the subject will see the test. After pressing the `Preview` button, the website will redirect to a new page like this:

[[images/manager_workflow_23.png]]

## Copying a test

This feature will make an exact copy of a selected test, but with a different name. Pressing `Copy` button will show the following prompt:

[[images/manager_workflow_24.png]]

There a new name for the copy will be entered.

## Viewing Results

Pressing the `Results` button will load the answers for the selected test

[[images/manager_workflow_26.png]]

## Sending links

[[images/manager_workflow_25.png]]

The file must have one email in each line, with no separators.

