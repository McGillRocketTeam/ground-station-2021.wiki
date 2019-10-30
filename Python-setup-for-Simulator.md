## Developer Setup:

1. Recommended using PyCharm community version or professional version. (Community is free and you can get Professional for free by entering school information, dont pay for it!)

2. Download [python 3.8.0](https://www.python.org/downloads/release/python-380/)

3. Download git: https://git-scm.com/download/win (Unix based OS should have git included)

4a. (Windows) Git download should come with program "git bash", open that as ADMINISTRATOR (right click icon and click run as admin) and navigate to a directory (cd command) where you would like to store this project

4b. (Unix) Open terminal and navigate to a directory (cd command) where you would like to store this project

5. In git bash, type: git clone https://github.com/McGillRocketTeam/ground-station-2020.git

6. Checkout either master or dev branch for Simulator using `git checkout master-tracker` or `git checkout dev-tracker` respectively (use dev branch for all development, merge in to master once code is definitely working)

7. Setup a virtual environment for your system, follow instructions [here](https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/26/python-virtual-env/) for command line, or [here](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html) if you'd prefer to setup the virtual environment in PyCharm.

8. cd to project directory

9. Run this line to install required dependencies: `pip3 install -r requirements.txt`

10. cd to the controller/ directory and run program with `python3 ./file_you_want_to_run.py`.


## Adding to requirements
First use `pip3 install -r requirements.txt` to ensure all dependencies are installed for the project

Then once you have added the dependencies needed for your code use:
`pip freeze > requirements.txt` to add your dependencies to the file