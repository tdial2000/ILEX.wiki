To install ILEX, first clone the repo:

`git clone https://github.com/tdial2000/ILEX.git -b <branch>`

If you haven't got a python Virtual enviroment, you can make one simply using the following command:

`python -m venv --system-site-packages <venv_filepath>/<venv_name>`

Once the git repo is cloned, `cd` into the folder and run the following command in the case you are using a venv:

`pip install .`

NOTE: Before running `pip install .` you can run `sh install_shrine.sh` to git clone the SHRINE code for DM Structure maximisation.

To start using the new venv, source the `activate` script:

`source <venv_filepath>/<venv_name>/bin/activate`

and to exit the venv:

`deactivate`

If using a Conda enviroment and the above script is not used, you will need to set the `ILEX_PATH`enviromental variable in the 
`ilex/__init__.py` file.

The installed ILEX package can be used with an interactive python kernel `ipython`. To use A jupyter notebook, the 
relevant jupyter packages will also need to be installed as they are not included in ILEX. 

# Alternative method
You could also add a `.pth` file in your `<venv_name>/lib/python3.9/site-packages/` folder and put the `./ILEX` path folder in there. i.e. create a file called `ilex.pth` in the `site-packages` folder within the virtual environment and put the `./ILEX` path in it. Make sure it is the ABSOLUTE path! 
