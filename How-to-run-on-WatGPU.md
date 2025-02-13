# Setup Guide for Running Benchmark on WatGPU

## Prerequisites
- Access to WATGPU cluster (UWaterloo CS department)

## Step-by-Step Installation

### 1. Connect to WATGPU Server
```bash
ssh your_username@watgpu.cs.uwaterloo.ca
```
> Note: Replace `your_username` with your UWaterloo username.

### 2. Clone the Repository
Navigate to your home directory and clone the project:
```bash
# Navigate to home directory
cd ~

# Clone the repository
git clone https://github.com/Blood-Glucose-Control/nocturnal-hypo-gly-prob-forecast.git
```

### 3. Set Up Python Environment
Navigate to the project directory and create a virtual environment:
```bash
# Enter project directory
cd nocturnal-hypo-gly-prob-forecast

# Create virtual environment with Python 3.11
python3.11 -m venv .noctprob-venv

# Activate the virtual environment
source .noctprob-venv/bin/activate
```
> Note: When you first ssh to the server, there is a base conda env and it came with python 11

### 4. Install Dependencies
With the virtual environment activated, install the required packages:
```bash
# Install required packages
pip install -r requirements.txt

# Install the project package in development mode
pip install -e .
```

### ⚠️ Critical Server Usage Policy
- **DO NOT RUN ANY SCRIPT ON THE WATGPU SERVER DIRECTLY**
- All script execution must be done through job submission using `sbatch`
- Example: `sbatch your_job.sh`
- Source: [How to submit a job](https://watgpu.cs.uwaterloo.ca/slurm.html)

## Job submission workflow:
- All of our scripts are located at `~/nocturnal-hypo-gly-prob-forecast/scripts/watgpu`
- Submit a sh script to the server
- In the sh script, you can call Python script
- Once submitted and done, in the same dir, you should see 2 extra files, one containing the output from the terminal during the run and the other containing any error. 

## Script
- Nav to `scripts/watgpu`
- Example of what job.sh could look like
```bash
#!/bin/bash

# To be submitted to the SLURM queue with the command:
# sbatch batch-submit.sh

# Set resource requirements: Queues are limited to seven day allocations
# Time format: HH:MM:SS
#SBATCH --time=00:00:20          # How long to run
#SBATCH --mem=3GB                # How many memory
#SBATCH --cpus-per-task=4        # How many task
##SBATCH --gres=gpu:1            # How many GPU (NOTE: ## means commented out, #SBATCH is a keyword not comment)

# Set output file destinations (optional)
# By default, output will appear in a file in the submission directory:
# slurm-$job_number.out
# This can be changed:
#SBATCH -o JOB%j.out # File to which STDOUT will be written
#SBATCH -e JOB%j-err.out # File to which STDERR will be written

# email notifications: Get email when your job starts, stops, fails, completes...
# Set email address
#SBATCH --mail-user=PUT_YOUR_EMAIL_HERE              # Who to notify
# Set types of notifications (from the options: BEGIN, END, FAIL, REQUEUE, ALL):
#SBATCH --mail-type=ALL

# Load up your conda environment
# Set up environment on watgpu.cs or in interactive session (use `source` keyword instead of `conda`)
source $HOME/nocturnal-hypo-gly-prob-forecast/.noctprob-venv/bin/activate

# Task to run
python $HOME/nocturnal-hypo-gly-prob-forecast/src/tuning/run_benchmark.py

# ENTER `sbatch jobs.sh` in your terminal to run the script
```

