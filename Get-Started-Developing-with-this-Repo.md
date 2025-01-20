# Setting up your project

## Ubuntu Instructions
1. In your local terminal, navigate to your desired project directory.
2. Run the following command: `git clone https://github.com/Blood-Glucose-Control/nocturnal-hypo-gly-prob-forecast.git`
3. Create a virtual environment with python 3.12 in your terminal in the projects root directory `python3.12 -m venv .noctprob-venv`
  - **NOTE:** If you're using a different .venv name then please make sure it's added to the .gitignore file and not pushed to our repo.
4. Activate the venv: `source .probnoct-venv/bin/activate`
  - Your terminal should now show the venv being active: 
    - `(.noctprob-venv) (3.9.4) cjrisi@scslt520:~/Projects/diabetes/nocturnal-hypo-gly-prob-forecast$ ` 

5. Now update your venv with the required packages for our project `pip install -r requirements.txt`
  - It's good to run this command after you pull from the remote repo and there were changes because we may have added new packages; it takes the longest to run the first time. Usually, it's quick.



