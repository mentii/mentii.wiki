## Prerequisites:
**pip:**  you have this already.

**virtualenv:**

    $ pip install virtualenv


## Create Virtual Environment (Do this once when you begin working on the backend):

In the Backend directory: ~/mentii/Backend, create your virtual environment:

    $ virtualenv <env_name>

## Activate Your Virtual Environment (Do this every time you work on the backend):

    $ source <env_name>/bin/activate

## Install Requirements (Do this every time you pull modifications from the repo):

    $ pip install -r requirements.txt

## When you need to add a new dependency:

Install it:

    $ pip install <new_dependency>

Then add it to the environment requirements:

    $ pip freeze > requirements.txt

## To deactivate the virtual environment (When you are done working):

    $ deactivate