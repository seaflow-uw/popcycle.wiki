popcycle pipeline analysis performs 1) filtration of Optimally Positioned Particles; 2) Manual Gating of cytometric populations; 3) Aggregate statistics for the different populations. The output of each steps is save into a sql database using sqlite3.

# Installation
1) Download the .zip file of the entire popcycle repository into your computer.

2) Unzip the file

3) Set up the paths of the necessary folders. To do so, edit the file globals.R in path/to/popcyle_repository/R/globals.R. 

4) Open the terminal and go to the directory where popcycle is unzipped, and type:
> bash setup.sh

This creates all the necessary directories, the popcycle database (popcycle.db), and install popcycle as an R package. The setup.R script should also install RSQLite and splancs packages if they are not already installed.
WARNINGS: The setup.sh has created a popcycle directory in ~/popcycle. This is different from the popcycle repository. 

# Initialization
1) First step is to set the parameters for the filtration method (notch and width). For this example, we are going to set the gating parameters using the last evt file collected by the instrument. Open an R session and type:
> library(popcycle)

> evt.file <- get.latest.file.with.day() # name of the latest evt file collected

> evt <- readSeaflow(paste(evt.location, evt.file, sep='/')) # load the evt file

> notch <- best.filter.notch(evt, notch=seq(0.1, 1.4, by=0.1),width=0.5, do.plot=TRUE) # this function helps you set the notch. WARNING: This is not fully tested, so it may not always work.

> setFilterParams(notch=notch, width=0.5) # or set the notch value to something else if you think appropriate

This last step will save the parameters in ~/popcycle/params/filter/filter.csv. Note that every changes in the filter parameters are automatically saved in the logs (~popcycle/logs/filter/filter.csv).

2) Second step is to set the gating for the different populations. WARNINGS: The order in which you gate the different populations is very important, choose it wisely. The gating has to be performed over optimally positioned particles only, not over an evt file.
In the R session, type:

> opp <- filter.notch(evt, notch=notch, width=0.5)

> setGateParams(opp, popname='beads', para.x='chl_small', para.y='pe') # Gating parameters for beads, used as internal standard. This is the first population to be gated

> setGateParams(opp, popname='synecho', para.x='fsc_small', para.y='pe') # Gating parameters for Synechococcus population. This population needs to be gated before you gate Prochlorococcus or picoeukaryote.

> setGateParams(opp, popname='prochloro', para.x='fsc_small', para.y='chl_small') # Gating parameters for Prochlorococcus population

> setGateParams(opp, popname='picoeuk', para.x='fsc_small', para.y='chl_small') # Gating parameters for picoeukaryote population
