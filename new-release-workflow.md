
This guide show how to release Assimbly.

## Set up Assimbly for a new release

Before creating a new release, Assimbly should be set up for the new release version. In the future this step will be automated.

To set up Assimbly for a new release, update the version on all `POM.xml` files with the new version, following the [Development Workflow](https://github.com/assimbly/gateway/wiki/development-workflow).

## New Release Workflow

When releasing a new version of Assimbly, we use some github actions to automate some of the tasks of the new release. For all the actions to work properly, we need to follow some steps.

See the diagram below to have an overview of the new release workflow:

![Workflow Diagram](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/new-release-diagram.png)

## New Release Steps

When everything is set up for a new release:

1. Open a new PR from develop to master/main:

   1. Open the PR either by navigating to the pull requests page or by clicking on the “x commits ahead” on the develop branch.
   2. Add the correct release label:

      * Major: adds 1.0.0 to the latest release tag
      * Minor: adds 0.1.0 to the latest release tag
      * Patch: adds 0.0.1 to the latest release tag

   3. Add a reviewer for that PR.

2. When the PR is ready and reviewed, the reviewer will merge it, this will trigger an action and draft new release notes, based on the release label you choose.

3. After the release notes are drafted, just review them to be sure there is no issue there and when you're happy with the result just publish them.

### **How make a new release (Step-by-step example)**

1. When everything is set up for a new release, open a PR from the development branch (develop) to the production branch (master), either by navigating to the pull requests page or by clicking on the “x commits ahead” from the develop branch.

![Step 1](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step1.png)

2. On the newly created PR add the corresponding release labels and also a reviewer. (In this specific example there was no one to add as a reviewer, since it’s a personal repo, so I merged it without a review).

![Step 2](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step2.png)

   * Major: adds 1.0.0 to the latest release tag
   * Minor: adds 0.1.0 to the latest release tag
   * Patch: adds 0.0.1 to the latest release tag

3. When the PR is reviewed and ready, the reviewer should merge it. This will trigger the release draft action and draft new release notes. As you can see in the picture below, the changes added following the [Development Workflow](https://github.com/assimbly/gateway/wiki/development-workflow), appear on the release notes grouped. And you can also see that the release label added 0.1.0 to the latest release which was 1.0.0.

![Step 3](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step3.png)
![Step 3.1](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step3.1.png)