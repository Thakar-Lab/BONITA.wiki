
If you just want to run steps 1 and 3 on a desktop and use a compute cluster, stop reading this and go to Analysis of BONITA data on a Desktop. For Windows, please read, Running BONITA on a Windows Desktop. 

## Install Python and Packages
For mac, please see Mac Python Install Notes below then continue here. Please install the lastest version of IntelPython 2 and use the pip to install necessary packages: 
* `pip  install --upgrade pip`
* `pip -v install numpy`
* `pip install scipy`
* `pip install requests`
* `pip install lxml`
* `pip install bs4`
* `pip install  deap`
* `pip install networkx==1.11`
* `pip install pandas`
* `pip -v install matplotlib`
* `pip install seaborn`

A different pip may need to be called to access Intel Python, depending on your path settings and previous python distributions. 

## Install BONITA
Now, we are ready to install BONITA itself. \
`git clone REPOSITORY NAME FROM PAPER`\
`cd BONITA`\
`make`


## Run BONITA
BONITA is now fully built, but special instructions must be used to run as well since no SLURM queue is available. Simply follow README instructions for running BONITA, but run find_rules_desktop.sh rather than find_rules_pathway_analysis.sh at step 2. If you are not planning to use your computer for a very extended period (at least 24 hours), consider using the parallel script find_rules_desktop_parallel.py  Please note that BONITA will be orders of magnitude slower when run on a single desktop and a single core rather than many cores on a compute cluster. 

## Mac Python Install notes
Python is used by the system for Mac OS, and newer versions of OS X have enhanced restrictions on modifying system-associated files. Thus, if using the system-default Python 2.x distribution, it is necessary to specify installation in user home locations with the pip option --home. However, in order to utilize the newest version of python, it’s recommended to use a python installation separate from the system one. This can be managed relatively easily after installing Homebrew (https://brew.sh/) with `_brew install python@2_`. Homebrew should install python into /usr/local/bin. If you also use Homebrew to install Python3, the different version-specific installs of tools such as pip can be referenced by pip2 (for python 2) or pip3 (for python3). Please use python 3 and pip2 for BONITA (call pip2 instead of pip for all BONITA-related package installations). If pip was previously installed, into /usr/local/bin separately from the Brew distribution of Python, it may be easiest to uninstall pip, and then obtain it again by installing Python 2 with Brew (which includes pip, already configured to install packages to a local package location). Otherwise, more advanced editing with PATH configuration might be necessary.