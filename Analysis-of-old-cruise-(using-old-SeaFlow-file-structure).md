# ReAnalyze cruises

## From previous SeaFlow file structure

### Conversion of sds to sfl file and upload into popcycle.db

1. Open the terminal and go to path/to/popcyle_repository/executable_scripts

2. type `python sds_to_sfl.py path/to/sds.tab path/to/cruise.sfl` where `path/to/sds.tab` is the path to the sds file you want to convert (use the concatenated sds.tab file, not the sds file of each single day), and `path/to/cruise.sfl` is the path where you want to save the new sfl file.

3. And then use the sfl uploader to upload the file into the database. To do that, load the fix_sfl library in python and run the bulk upload function:

```sh
$ python
$ import fix_sfl as fs
$ fs.insert_file_bulk('path/to/cruise.sfl') 
```
where `path/to/cruise.sfl` is the path of the new sfl file.


### Play
1) To Filter opp, create vct and perform aggregate statistics for every evt files from the cruise and upload everything into popcycle.db, perform this 2 steps:

* Initialization step to set up both filter and gating parameters

* Then, type `> run.filter.v1('path/to/old_cruise')`

2) If you don't want to redo to filtration step, but still want to create opp and vct table and perform aggregate statistics for every evt files from the cruise and upload everything into popcycle.db, perform this 2 steps:

* Initialization step to set up gating parameters

* Then, type `> run.gating.v1('path/to/old_cruise')`

3) If you don't want to redo to filtration and classification step, but just want to create opp, vct table form the old cruise and perform aggregate statistics for every evt files from the old cruise and upload everything into popcycle.db, just type:

* `> run.stats.v1('path/to/cruise/julian_day/opp_files')`
