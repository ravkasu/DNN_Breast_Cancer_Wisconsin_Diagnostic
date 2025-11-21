# DNN_Breast_Cancer_Wisconsin_Diagnostic
Deep Neural Networks Assignment
# Project & Environment Setup
# 1. create project folder and venv
mkdir DNN_Breast_Cancer_Wisconsin_Diagnostic && cd DNN_Breast_Cancer_Wisconsin_Diagnostic
# [No Need to learn any internal just commands to start the process]
python3 -m venv .venv
# 2. activate venv (mac/linux)[No Need to learn]
source .venv/bin/activate
# on Windows (PowerShell): 
.venv\Scripts\Activate.ps1

# install only allowed libraries (no sklearn models, no TF/PyTorch) [No Need to learn]
pip install --upgrade pip
pip install numpy pandas matplotlib jupyterlab

# create folders
mkdir data notebooks outputs
# start jupyterlab (or open VSCode notebook)
jupyter lab (started)
