# CMSC 150 Tools
Includes diet solver, polynomial regression, and quadratic spline interpolation tools.

## Features
### Diet solver
- Choose from a selection of foods
- Minimize cost while still keeping in line with nutrient and calorie requirements

### Polynomial regression
- Performs polynomial regression on a given set of points
- Estimates a desired value based on the calulated model and desired order for the polynomial

### Quadratic spline interpolation
- Creates splines for interpolation based on a given set of points
- Estimates a desired value based on the calculated model

Also, cat.

## Requirements
Tested on Python 3.10.12.

Check [the Python website](https://www.python.org/downloads/) for installation (or for apt users, `sudo apt update && sudo apt install python3`).

## Installation
Install the program and its requisite packages using
```
git clone https://github.com/zdmgg/cmsc150_proj
cd cmsc150_proj
pip install -r requirements.txt
```

Run the program using streamlit:
```
streamlit run Start.py
```

The website can also be accessed at [glindro150.streamlit.app](https://glindro150.streamlit.app)

## Usage
After running `streamlit run Start.py` or accessing the website, the tools should load shortly on your browser.