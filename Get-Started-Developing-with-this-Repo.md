# Setting up your project

## Ubuntu Instructions
### Local repo
This is just creates a local version of this repository so you can start making your own changes
1. In your local terminal, navigate to your desired project directory.
2. Run the following command: `git clone https://github.com/Blood-Glucose-Control/nocturnal-hypo-gly-prob-forecast.git`

### Local environment
This ensures that everyone is working with the same tools and that the code you write will run on everyone else's machine, including our model training servers. 
3. Create a virtual environment with python 3.12 in your terminal in the projects root directory `python3.12 -m venv .noctprob-venv`
  - **NOTE:** If you're using a different .venv name, please ensure it's added to the .gitignore file and not pushed to our repo.
4. Activate the venv: `source .noctprob-venv/bin/activate` or `.noctprob-venv\Scripts\Activate.ps1` on Windows
  - Your terminal should now show the venv being active: 
    - `(.noctprob-venv) cjrisi@scslt520:~/Projects/diabetes/nocturnal-hypo-gly-prob-forecast$ ` 
5. Now update your venv with the required packages for our project `pip install -r requirements.txt`
  It's good to run this command after you pull from the remote repo and there were changes because we may have added new packages; it takes the longest to run the first time, but it's usually quick.
### pip-install package
We've made this repo pip-installable we highly recommend you install and never use local file paths. Everything you need should be importable from /src/.

6. In the project directory run `pip install -e .`
  - Read more about this [here](https://goodresearch.dev/setup#create-a-pip-installable-package-recommended).

Congratulations! You're ready to start contributing to our project.


## Pull Requests
Please run pre-commit and resolve any errors before making a PR.
### Run pre-commit
`pre-commit run --all-files`

### Testing
`pytest -v`

