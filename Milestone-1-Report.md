## Introduction
The chosen project is called ByteWalk, and it is a photo-sharing web application built in Django. We found it by searching Github for Django projects that did not already have Github Actions set up. The reason for seeking out a Django project was that all group members are confident using Python, and two out of three group members have experience using Django. ByteWalk is a full-stack, non-trivial web application that has had multiple contributors over the last two years. There is a lot of refactoring potential for this project, since it uses Django 3 rather than Django 4, which is the current Django version. It will also be interesting to explore because it involves complex features such as authentication and file sharing.

## Migration to CI 

Migrating ByteWalk to CI required creating workflow files and updating dependencies to modern conventions.

The first challenge to moving ByteWalk to CI is that conventions for Django project dependencies have changed from a requirements.txt file to using a Pipfile. Without changing these conventions, group members had difficulties importing the dependencies needed to run the project as-is. So, the first PR merged to the develop branch of the project fixes those issues by converting the requirements.txt file to a Pipfile and Pipfile.lock.

The second challenge was to verify that the project, in its current state, works well enough for us to move it to CI. Since ByteWalk is a web application, group members are able to clone the repository and run the web application locally given the correct environment configuration. Not all of the endpoints in ByteWalk seem to be working as expected, but we were at least able to find some endpoints that were working and write tests to automatically detect what we were checking for manually (e.g. an initial 200 response from /register and /login endpoints while the server is running). The build-and-test workflow further describes the process of converting the build process to CI.

### Workflow 1: Build and Test

The first workflow builds the project and executes tests. Using a matrix build, the workflow builds the project and runs tests using python versions 3.7 through 3.10. For it to pass, we needed to conditionally disable a django-heroku import within settings.py based on environment variables. Since Github CI uses sqlite for testing, and Heroku only uses PostgreSQL, there was a "schema error" due to conflicts between the two SQL types. Heroku is a deployment platform so we were able to implement an environment variable, such that when the ENVIRONMENT value is set to "github", the heroku code is not run.

This project came without test scripts, so for this workflow, we had to write our own. We decided to do the bare minimum in this regard because this milestone focuses on continuous integration and not testing. As long as the tests we wrote are valid tests, they work for this case. There was no need at this stage of the project to write extensive unit tests with high code coverage, which would be ideal for this kind of CI.

With this workflow, we didn't want to have to install the dependencies each time. To avoid this you can cache the dependencies and install them from the cache, in theory. In practice, we had problems with the implementation, specifically installing the dependencies from the cache. You can see line 39 of this workflow file [here](https://github.com/kgabriel113/ByteWalk/blob/62fe3ae776ed69032d12589985616c10287ba133/.github/workflows/django.yml), where we successfully check if the dependencies are cached and do not conventionally install them when they are cached, but this was eventually removed because we were unable to install them from the cache.

### Workflow 2: Project Management

The second workflow is for project management. "Auto request reviews" imports a Github Community Action to automatically request reviews from the rest of the contributors when one contributor creates or reopens a pull request. This workflow uses a community action called "Auto Request Review". In addition to being called from the .yml file inside the .github/workflows/ directory describing the workflow, the action requires a configuration .yml file inside .github/ directory (but outside the /workflows/ directory) to specify which GitHub users, or groups of users, should have their reviews requested. In the configuration file used in this project, we also enabled the workflow to run for draft pull requests, and disabled the workflow for pull requests containing the keyword "NOREVIEW" in the title. These features are available to the GitHub Action via an "options" section in the configuration file.

We also tried to create a third workflow, also for project management, to automatically merge pull requests after they have received enough reviews. As of the milestone deadline, this workflow is a work in progress. 

## CI Change Scenario 
A common development scenario involves a contributor pushing changes to a feature branch and then making a pull request from the feature branch into the develop branch. Any changes made should build correctly and pass the testing suite. Building and testing are automated by the django.yml workflow.

***
[[images/matrix_build.png]]

_Example of the build and test workflow after a correct run_
***

When the automated builds and testing passes, it is still important for a human to review the changes. The another workflow, request_pr_approval.yml, that requests the other project contributors to add their review to a pull request.

***
[[images/pr_manual_request_review.png]]

_Example of requesting reviews without the workflow._

***
[[images/pr_workflow_request_review.png]]

_Example of the github bot requesting reviews using the new workflow._
***

## Team work log 
|**Date**|**Description**|**Contributors**|**Duration**|
|:-------:|:----:|:----:|:-----:|
|27-01-2022|Group meeting|Eric, Kathryn, & Taimur|2h|
|02-02-2022|Searching for an open source project|Eric|30m|
|15-02-2022|Searching for an open source project|Kathryn|2h|
|16-02-2022|Searching for a project|Kathryn|2h|
|16-02-2022|Searching for a project|Taimur|30m|
|17-02-2022|Searching for a project|Eric, Kathryn|1h|
|19-02-2022|Deciding on a project|Eric, Kathryn, & Taimur|30m|
|19-02-2022|Fork project and set up project board|Kathryn|20m|
|19-02-2022|Learning Django basics|Kathryn|2h|
|22-02-2022|Group meeting|Eric, Kathryn, & Taimur|2h|
|22-02-2022|Trying to get the project to build, with modifications using get-project-running branch|Eric, Kathryn, & Taimur|3h|
|24-02-2022|Researched testing and wrote the first test script|Eric|1h|
|24-02-2022|Merge get-project-running branch to develop|Eric & Kathryn|2h|
|24-02-2022|Start Milestone 1 report|Kathryn|40m|
|24-02-2022|New branch for first CI workflow|Eric, Kathryn|2h|
|25-02-2022|Finish build and test script workflow|Eric|2h|
|25-02-2022|Help with build and test script workflow|Kathryn|20m|
|25-02-2022|Automatic review request workflow|Kathryn|1h|
|25-02-2022|Format Log Table in Milestone 1 Report|Taimur|1h|
|25-02-2022|Finish Milestone 1 Report|Kathryn|2h|
|25-02-2022|Last Additions to workflow 1 section of report|Eric|45m|
