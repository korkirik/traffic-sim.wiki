#### Necessary libraries.

Make sure you have bokeh and pandas. To install them type in the terminal:
`pip install bokeh` and
`pip install pandas`


#### Traffic sim works in two steps:
1. simulation runs and generates data files (.json) for nodes and agent locations by running `python main.py`
2. then these files are used to create interactive visualization. See details below.

#### Server
Server is launched by typing in terminal commands
1. activating virtual environment (if it was set up, if not skip this step)
2. navigating to the project directory
3. starting server

#### Example
1. `source /home/user/Documents/user_env/bin/activate` 
2. `cd /home/user/Documents/traffic-simulation/src/`
3. `bokeh serve --show geo_interactive.py `


*geo_interactive.html* will be generated and a page will be opened by a web-browser.
It is available at
>  http://localhost:5006/interactive