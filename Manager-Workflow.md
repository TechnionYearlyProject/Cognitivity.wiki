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
