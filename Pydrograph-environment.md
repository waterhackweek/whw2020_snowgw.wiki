This is the process for creating a conda environment to run the pydrograph package:

1. Clone the pydrograph repo in a terminal window in JupyterLab

`git clone https://github.com/aleaf/pydrograph.git`

2. cd into pydrograph directory. Open the requirements.yml file and add the following under dependencies:
- shapely
- geopandas
- contextily

3. Save the edited requirements.yml file and enter:

`conda env create -f requirements.yml`

4. To activate the environment:

`conda activate pydrograph`

5. Install to site_packages folder 

`python setup.py install`