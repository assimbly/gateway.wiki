This page works as a guide for the correct workflow to develop and make changes on Assimbly.

## Development

For more detailed information about Assimbly development see:

* [https://github.com/assimbly/gateway/wiki/development](https://github.com/assimbly/gateway/wiki/development)

## Automations

In order to automate some of the most time consuming tasks, we created a workflow that run Github actions in the background.
For all those automations to work properly, we need to follow some steps as we develop Assimbly.

In this guide you will have all the information on how to properly make changes on Assimbly.

## Development workflow

See the diagram below to have a overview of the workflow:

![Workflow Diagram](https://github.com/assimbly/documentation/blob/master/development-tutorial/development-diagram.png)

**Note:**This workflow should be used for any changes that should be referred in the release notes.

**Here is a step-by-step example of how to add a new feature:**

1. Create an issue called “Adding a new feature” with the “feature” label

![Step 1](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step1.png)

2. The workflow will then create a branch called “feature/issue-x/adding-a-new-feature” based on the develop branch, as well as a matching PR from that branch to develop.

![Step 2](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step2.png)
![Step 2.1](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step2.1.png)

3. Locally pull and checkout to that newly created branch and add your new feature there

![Step 3](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step3.png)

4. Commit and push the changes, which will show up in the PR created by the workflow

![Step 4](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step4.png)
![Step 4.1](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step4.1.png)

5. After all changes are done and pushed, you can merge it and delete that branch

![Step 5](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step5.png)

6. After merging and deleting the branch, you can now close the issue

![Step 6](https://github.com/assimbly/documentation/blob/master/development-tutorial/Step6.png)

## Available Issue Labels

When creating new issues for changes you should use one of the following labels:

* feature / enhancement
* fix / bugfix / bug
* chore / wip