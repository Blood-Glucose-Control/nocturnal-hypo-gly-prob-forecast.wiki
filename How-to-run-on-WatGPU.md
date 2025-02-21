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

### Job submission workflow:
- All of our scripts are located at `~/nocturnal-hypo-gly-prob-forecast/scripts/watgpu`
- Submit a sh script to the server
- In the sh script, you can call Python script
- Once submitted and done, in the same dir, you should see 2 extra files, one containing the output from the terminal during the run and the other containing any error. 

## Script
- Nav to `scripts/watgpu` to checkout the examples

### SLURM Quick Reference Guide

Source: [https://watgpu.cs.uwaterloo.ca/slurm.html#slurm](https://watgpu.cs.uwaterloo.ca/slurm.html#slurm)

## Basic Resource Monitoring

### CPU Status
```bash
sinfo -o "%C"
```
Output shows: CPUS(A/I/O/T)
- A: Allocated (in use)
- I: Idle (available)
- O: Other (down/maintenance)
- T: Total CPUs

### GPU Status
```bash
sinfo -o "%n %G"
```
Shows available GPUs per node

### Memory Status
```bash
sinfo -o "%n %m"
```
Shows memory (MB) per node

## Job Management

### View Jobs
```bash
# Check your jobs
squeue -u $USER

# Check all jobs with details
squeue -o "%.18i %.9P %.15j %.8u %.2t %.10M %.6D %C %.6m" | grep $USER
# Shows: JobID, Partition, JobName, User, State, Time, Nodes, CPUs, Mem
```

### Control Jobs
```bash
# Cancel a specific job
scancel <jobid>

# Cancel all your jobs
scancel -u $USER
```
