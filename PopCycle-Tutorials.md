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

The function setFilterParams saves the parameters in ~/popcycle/params/filter/filter.csv. Note that every changes in the filter parameters are automatically saved in the logs (~popcycle/logs/filter/filter.csv).

2) Second step is to set the gating for the different populations. WARNINGS: The order in which you gate the different populations is very important, choose it wisely. The gating has to be performed over optimally positioned particles only, not over an evt file.
In the R session, type:

> opp <- filter.notch(evt, notch=notch, width=0.5)

> setGateParams(opp, popname='beads', para.x='chl_small', para.y='pe') # Gating parameters for beads, used as internal standard. This is the first population to be gated

> setGateParams(opp, popname='synecho', para.x='fsc_small', para.y='pe') # Gating parameters for Synechococcus population. This population needs to be gated before you gate Prochlorococcus or picoeukaryote.

> setGateParams(opp, popname='prochloro', para.x='fsc_small', para.y='chl_small') # Gating parameters for Prochlorococcus population

> setGateParams(opp, popname='picoeuk', para.x='fsc_small', para.y='chl_small') # Gating parameters for picoeukaryote population

Similar to the setFilterParams function, setFilterParams saves the gating parameters and order in which the gating was performed in ~/popcycle/params/params.RData, parameters for each population are also separately saved as a .csv file. Note that every changes in the gating parameters are automatically saved in the logs (~popcycle/logs/params/).


# EVALUATION

Now that the filter and gating parameters are set, popcycle will apply these filter and gating parameters for every new evt files collected by the instrument and generate aggregate statistics for each population. All these steps are wrapped into one single function:

> evaluate.last.evt() 

Here are the details of the different steps that this function is performing:

1) First, popcycle loads the filter parameters
> params <- read.csv(paste(param.filter.location,"filter.csv", sep='/'))

2) Filter opp
> opp <- filter.evt(evt, filter.notch, width = params$width, notch = params$notch)

3) Upload the opp into the database (and saving the cruise ID and the file name for each particle).

> upload.opp(opp.to.db.opp(opp, cruise.id, file.name))

4) Apply the gating parameters defined by the manual method for each population
> vct <- classify.opp(opp, ManualGating, param.gate.location) # param.gate.location indicate the path where the gating parameters are saved.

5) Upload the particle assignment into the database (and saving the cruise ID and the file name for each particle).

> upload.vct(vct.to.db.vct(vct, cruise.id, file.name, 'Manual Gating'))

6) Finally, popcycle will performs aggregate statistics for each population. To calculate cell abundance, we need to know the flow rate and acquisition time of the instrument for each file as well as the opp/evt ratio. Informations related to the instrument are automatically recorded in SeaFlow Log files (.sfl) and stored in a table called 'sfl' in the database. The opp/evt ratio is also stored in a table called 'opp_evt_ratio' in the database. Aggregate statisitics are then calculated and recorded in a table called 'stats' in the database.

> insert.stats.for.file(file.name)

