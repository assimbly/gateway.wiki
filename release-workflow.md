
This guide shows how to release Assimbly.

## Updating the release version number

Before working on a new milestone, we need to update the version number. (In the future this step will be automated).

### Manual update

The release number is the same for the base, runtime, and gateway repository.

1. Create an issue for each repository.
2. Check out the issue branch locally.
3. Run the the "updateRelease" script:

`updateRelease 1.2.0` 

The script can be found in the bin directory of each project. After the update developers can use the normal [Development Workflow](https://github.com/assimbly/gateway/wiki/development-workflow).

## Release Workflow

When releasing a new version, we use some GitHub Actions to automate some tasks. For all the actions to work properly, you need to follow the steps in the diagram below:

![Workflow Diagram](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/new-release-diagram.png)

## Step-by-step example

1. Open a new Pull Request

When everything is set up for a new release, open a PR from the development branch (develop) to the production branch (master). This can be done to either navigate to the pull requests page or by clicking on the “x commits ahead” from the develop branch.

![Step 1](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step1.png)

2. Add the correct release label:

      * Major: adds 1.0.0 to the latest release tag
      * Minor: adds 0.1.0 to the latest release tag
      * Patch: adds 0.0.1 to the latest release tag

On the newly created PR add the corresponding release labels and also a reviewer. (In this specific example there was no one to add as a reviewer, since it’s a personal repo, so I merged it without a review).

![Step 2](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step2.png)


3. Merge the PR

When the PR is reviewed and ready, the reviewer should merge it. This will trigger the release draft action and draft new release notes. As you can see in the picture below, the changes added following the [Development Workflow](https://github.com/assimbly/gateway/wiki/development-workflow), appear on the release notes grouped. And you can also see that the release label added 0.1.0 to the latest release which was 1.0.0.

![Step 3](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step3.png)
![Step 3.1](https://github.com/assimbly/documentation/blob/master/new-release-tutorial/Step3.1.png)