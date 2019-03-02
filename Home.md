Welcome to the FollowUpward wiki!

# This is a simple learning project for machine learning creating a crypto application in Python 3

## Frameworks
* Catalyst to get historic data and to connect to a trading platform
* Tensorflow for the machine learning part
* Jupyter notebooks to use Google Colab

## Status 
* Feature generation part in pretty good shape
* Linear classifier just running based on Colab examples - requires better understanding to optimize 

## Hurdles and containments
### Debugger in Jupyter
no real good debugger available for Jupyter notebooks. 
Containment: minimize Jupyter notebook source and move longer code into .py files that can be locally tested before used by a Colab Jupyter notebook.

### Sync local source code with Colab
Use Github as intermediate. 

### pickle fails to read feature files
_ModuleNotFoundError: No module named 'pandas.indexes'_ is issued due to different python version with incompatible pickle formats. Especially, Catalyst uses another python version than Colab.
A possible but not yet implemented containment can be a neutral file format with possible impact on size and performance. May be a tensorflow format would be a solution as it should be performance optimized for tensorflow.