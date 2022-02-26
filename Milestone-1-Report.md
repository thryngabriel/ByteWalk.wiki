## Introduction
The chosen project is called ByteWalk, and it is a photo-sharing web application built in Django. We found it by searching Github for Django projects that did not already have Github Actions set up. The reason for seeking out a Django project was that all group members are confident using Python, and two out of three group members have experience using Django. ByteWalk is a full-stack, non-trivial web application that has had multiple contributors over the last two years. There is a lot of refactoring potential for this project, since it uses Django 3 rather than Django 4, which is the current Django version. It will also be interesting to explore because it involves complex features such as authentication and file sharing.

## Migration to CI 
(describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.)
Explain the CI workflows you have set up.

To move to GitHub CI, workflow files were needed and also we needed to update dependency conventions.

The first challenge to moving ByteWalk to CI is that conventions for Django project dependencies have changed from a requirements.txt file to using a Pipfile. Without changing these conventions, group members had difficulties importing the dependencies needed to run the project as-is. So, the first PR merged to the develop branch of the project fixes those issues by converting the requirements.txt file to a Pipfile and Pipfile.lock.

The second challenge was to verify that the project, in its current state, works well enough for us to move it to CI. Since ByteWalk is a web application, group members are able to clone the repository and run the web application locally given the correct environment configuration. Not all of the endpoints in ByteWalk seem to be working as expected, but we were at least able to find some endpoints that were working and write tests to automatically detect what we were checking for manually (e.g. an initial 200 response from /register and /login endpoints while the server is running).

The build-and-test workflow further describes the process of converting the build process to CI.


#### *Run Commands:*
-----------------------------------

  1.`pip install pipenv`
 
  2.`python -m pipenv install`
 
  3.`python -m pipenv shell`
 
  4.`python manage.py migrate`
 
  5.`python manage.py runserver`

### Workflows

The first workflow builds the project and executes tests. Using a matrix build, the workflow builds the project and runs tests using python versions 3.7 through 3.10. For it to work, we needed to conditionally disable a django-heroku import based on environment variables. Since Github CI uses sqlite for testing, and Heroku only uses PostgreSQL, there was a "schema error" due to conflicts between the two SQL types. Heroku is a deployment platform not needed for this milestone, so for the sake of GitHub Actions we found it safe to avoid running the Heroku code since we are not currently deploying to Heroku.

The second workflow is for project management. "Auto request reviews" imports a Github Community Action to automatically request reviews from the rest of the contributors when one contributor creates or reopens a pull request. This workflow uses a community action called "Auto Request Review". In addition to being called from the .yml file inside the .github/workflows/ directory describing the workflow, the action requires a configuration .yml file inside .github/ directory (but outside the /workflows/ directory) to specify which GitHub users, or groups of users, should have their reviews requested. In the configuration file used in this project, we also enabled the workflow to run for draft pull requests, and disabled the workflow for pull requests containing the keyword "NOREVIEW" in the title. These features are available to the GitHub Action via an "options" section in the configuration file.

We also tried to create a third workflow, also for project management, to automatically merge pull requests after they have received enough reviews.

## CI Change Scenario 
(describe a sample scenario with screen shots that shows the CI workflows at work)

### Workflow 1: Build and test

### Workflow 2: Automatically request PR review



## Team work log 
(describe a log book of all work that team members performed on this project, including times and tasks performed.)
* 27 January: Group meeting (2h), Eric, Kathryn, & Taimur
* 15 February: Searching for an open source project (2h), Kathryn
* 16 February: Searching for a project (2h), Kathryn
* 17 February: Searching for a project (1h), Eric, Kathryn
* 19 February: Deciding on a project (30m), Eric, Kathryn, & Taimur
* 19 February: Fork project and set up project board (20m), Kathryn
* 19 February: Learning Django basics (2h), Kathryn
* 22 February: Group meeting (2h), Eric, Kathryn, & Taimur
* 22 February: Trying to get the project to build, with modifications using get-project-running branch (3h), Eric, Kathryn, & Taimur
* 24 February: Merge get-project-running branch to develop, Eric & Kathryn
* 24 February: Start milestone report (40m), Kathryn
* 24 February: New branch for CI workflows
