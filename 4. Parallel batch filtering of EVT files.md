## Running the analysis

The bottleneck when re-analyzing a cruise is filtering particles in EVT files down to OPP data.  It's possible to speed this process up by using more than one core.

First load the library and setup the EVT data location, project directory, and cruise name. Project directory for `set.project.location` must be new- it will not rewrite if already in existence.  

```R
library(popcycle)
set.evt.location("~/sample-evt")
set.project.location("~/filter-demo")
set.cruise.id("foo")
```

Next get a list of EVT files at `evt.location` and filter the first ten files using two cores.  Any EVT files which produced no OPP data will be returned from `filter.evt.files.parallel`.  This could happen if the EVT file is empty, corrupted, or if no particles made it through filtering.

```R
# Get a list of evt files at evt.location
evt.files <- get.evt.list()

# Filter the first ten EVT files using two cores.
evt.files.without.opp <- filter.evt.files.parallel(evt.files[1:10], 1.2, .5, cores=2)
```

OPP data and OPP-to-EVT ratios should now be available in the sqlite database.  This step can be repeated again and new OPP data will be added to the current database, for example if you wanted to filter the next ten EVT files.

If for any reason you want to start the analysis over from a fresh database, you can use `reset.db()` to reset the sqlite database.