## Developer Setup:

1. Recommended using PyCharm community version or professional version. (Community is free and you can get Professional for free by entering school information, dont pay for it!)

2. Download git: https://git-scm.com/download/win 

3. Git download should come with program "git bash", open that as ADMINISTRATOR (right click icon and click run as admin) and navigate to a directory (cd command) where you would like to store this project

4. In git bash, type: git clone https://github.com/McGillRocketTeam/ground-station.git 

5. cd to project directory

6. Run this line to install required dependencies: `pip3 install -r requirements.txt`

7. Download python 3.6.x ( https://www.python.org/downloads/ )

7. cd to the controller/ directory and run program with `python3 ./../view.py`.


## Adding to requirements
First use `pip3 install -r requirements.txt` to ensure all dependencies are installed for the project

Then once you have added the dependencies needed for your code use:
`pip freeze > requirements.txt` to add your dependencies to the file