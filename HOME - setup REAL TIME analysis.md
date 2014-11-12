# Installation (only for OSX)
1. Clone the popcycle git repository into your computer. This will create a popcycle-master folder in the root of the computer. Open the terminal and type

 ```sh
 $ cd ~
 $ git clone https://github.com/uwescience/popcycle.git popcycle-master
 ```

2. Install popcycle package and its dependencies, such as `RSQLite` and `splancs` packages if they are not already installed

 ```sh
 $ cd ~/popcyle-master/
 $ Rscript setup.R
 ```

3. Then copy the `computer` folder from `popcycle-master` to the root to install all the files necessary to set up the `cron` jobs and more.

 ```sh
 $ cp ~/popcyle-master/computer/* ~
 ```

4. On the SeaFlow computer (not Mac mini), share that SeaFlow data folder.

    * Open the Command Prompt window, click `Start`, point to `All Programs`, click `Accessories`, right-click `Command Prompt`, and then click `Run as administrator`.

    * If the User Account Control dialog box appears, confirm that the action it displays is what you want, and then click `Yes`.

    * Type:
    ```sh
    $ net share evt=C:Users/seaflow/Desktop/seaflow/datafiles/evt
    ```

5. Then back to Mac computer, mount a disk to access all the SeaFlow files.

 ```sh
 $ mount -t smbfs //user@your.samba.server/evt /Volumes/evt
 ```



# Initialization
Once the SeaFlow instrument is collecting some seawater samples, set the parameters for the real-time analysis

1. The first step is to indicate where the data are located and where to save the project

    ```r
    library(popcycle) 
    set.cruise.id("foo")
    set.evt.location("/path/to/evt/files") # e.g., "/Volumes/cruise.id/evt"
    set.project.location("/path/to/project") # e.g., "~/Cruise.id_project"
    ```

2. The second step is to set the parameters for the filtration method, i.e., the `width`(to adjust the alignment of the instrument) and the `notch` (to adjust the focus of the instrument) . The `notch` represents the the ratio D/fsc_small and  depends on how the PMTs of D1/D2 and fsc_small were set up, the `width` represents the acceptable difference between D1 and D2 for a particle to be considered 'aligned', it is usually set between 0.1 and 0.5. For this example, we are going to choose the `notch` using the latest evt file collected by the instrument (but you choose any evt file that you want, of course). The `width` is  set to 0.2. Open an R session and type:

    ```r
    # name of the latest evt file collected
    file.name <- get.latest.evt.with.day() 
    # load evt file
    evt <- readSeaflow(paste(evt.location, file.name, sep='/')) # load the evt file
    # Set the width and find the best notch parameter
    width <- 0.2
    notch <- best.filter.notch(evt, notch=seq(0.5, 1.5, by=0.1),width=width, do.plot=TRUE)
    # to plot the filtration step, use the following function
    plot.filter.cytogram(evt, notch=notch, width=width)
    ```
    
  Once you are satisfy with the filter parameters, you can filter `evt` to get `opp` by typing:
  
    `opp <- filter.notch(evt, notch=notch, width=width)`


    IMPORTANT: To save the filter parameters so the filter parmaters will be apply to all new evt files, you need to call the function: 
    
    `setFilterParams(notch=notch, width=width)` 

This function saves the parameters in ~/popcycle/params/filter/filter.csv. Note that every changes in the filter parameters are automatically saved in the logs (~popcycle/logs/filter/filter.csv).


2. Second step is to set the gating for the different populations. WARNINGS: The order in which you gate the different populations is very important, choose it wisely. The gating has to be performed over optimally positioned particles only, not over an evt file. In this example, you are going to first gate the 'beads' (this is always the first population to be gated.). Then we will gate 'Synechococcus' population (this population needs to be gated before you gate Prochlorococcus or picoeukaryote), and finally 'Prochlorococcus' and 'picoeukaryote' population. After drawing your gate on the plot, right-click to finalize.
In the R session, type:

    ```r
    file.name <- get.latest.evt() # name of the latest evt file collected
    opp <- get.opp.by.file(file.name)
    setGateParams(opp, popname='beads', para.x='fsc_small', para.y='pe')
    setGateParams(opp, popname='synecho', para.x='fsc_small', para.y='pe')
    setGateParams(opp, popname='prochloro', para.x='fsc_small', para.y='chl_small')
    setGateParams(opp, popname='picoeuk', para.x='fsc_small', para.y='chl_small')
    ```

    Similar to the `setFilterParams` function, `setGateParams` saves the gating parameters and order in which the gating was performed in `~/popcycle/params/params.RData`, parameters for each population are also separately saved as a `.csv` file. Note that every changes in the gating parameters are automatically saved in the logs (`~popcycle/logs/params/`).

    Note: If you want to change the order of the gating, delete a population, or simply restart over, use the function 
    <code>resetGateParams()</code>
    
3. To cluster the different population according to your manual gating, type:

    ```r
    vct <- classify.opp(opp, ManualGating)
    ```
4. To plot the cytogram with clustered populations, use the following function:

    ```r
    opp$pop <- vct
    par(mfrow=c(1,2))
    plot.vct.cytogram(opp, para.x='fsc_small', para.y='chl_small')
    plot.vct.cytogram(opp, para.x='fsc_small', para.y='pe')
    ```



# Play

Now that the filter and gating parameters are set, you can tell the computer to apply the filter and gating parameters after each new file collected by the instrument. To do that, you will need to edit the `crontab` table to tell the computer to execute every three minutes the wrapping function `evaluate.last.evt()`that will automatically   apply the filter and gating parameters for every new evt files and generate aggregate statistics for each population.

# Visualization
All plots can be visualized in the web browser. To do so, type in the terminal:

 ```sh
 $ open ~/*html
 ```