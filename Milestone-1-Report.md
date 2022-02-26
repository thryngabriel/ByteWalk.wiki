## Introduction
The chosen project is called ByteWalk, and it is a photo-sharing web application built in Django. We found it by searching Github for Django projects that did not already have Github Actions set up. The reason for seeking out a Django project was that all group members are confident using Python, and two out of three group members have experience using Django. ByteWalk is a full-stack, non-trivial web application that has had multiple contributors over the last two years. There is a lot of refactoring potential for this project, since it uses Django 3 rather than Django 4, which is the current Django version. It will also be interesting to explore because it involves complex features such as authentication and file sharing.

## Migration to CI 
(describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.)
Explain the CI workflows you have set up.

The first challenge to moving ByteWalk to CI is that conventions for Django project dependencies have changed from a requirements.txt file to using a Pipfile. Without changing these conventions, group members had difficulties importing the dependencies needed to run the project as-is. So, the first PR merged to the develop branch of the project fixes those issues by converting the requirements.txt file to a Pipfile and Pipfile.lock.


#### *Run Commands:*
-----------------------------------

  1.`pip install pipenv`
 
  2.`python -m pipenv install`
 
  3.`python -m pipenv shell`
 
  4.`python manage.py migrate`
 
  5.`python manage.py runserver`

The first workflow builds the project and executes tests.

The second and third workflows are for project management. "Auto request reviews" imports a Github Community Action to automatically request reviews from the rest of the contributors when one contributor creates or reopens a pull request. "Auto merge workflow" merges pull requests that have received two approvals.


## CI Change Scenario 
(describe a sample scenario with screen shots that shows the CI workflows at work)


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
