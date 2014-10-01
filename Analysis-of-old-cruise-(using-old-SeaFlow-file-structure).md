# ReAnalyze cruises

## From previous SeaFlow file structure

### Conversion of sds to sfl file and upload into popcycle.db

1.  Open the terminal and go to path/to/popcyle_repository/executable_scripts

2.  type `python sds_to_sfl.py path/to/sds.tab path/to/cruise.sfl` where `path/to/sds.tab` is the path to the sds file you want to convert (use the concatenated sds.tab file, not the sds file of each single day), and `path/to/cruise.sfl` is the path where you want to save the new sfl file.

3.  we need to format the cruise.sfl file to be compatible with the (poorly written) sfl uploader. Start an R session and remove duplicate file name, if any, then add a column for the file duration:
```r
> sfl <- read.delim('path/to/cruise.sfl')
> id <- which(duplicated(sfl[,c("day","file")]) == TRUE)
> if(id > 0) sds <- sfl[-id,]
> sfl$FILE.DURATION <- 180
> write.delim(sfl, "path/to/cruise.sfl")
```
Then, in a text editor, replace "." by " " in the header of the CRUISE.SFL and save the file.

4.  Use the sfl uploader to upload the file into the database. To do that, load the fix_sfl library in python and run the bulk upload function:

```sh
$ python
$ import fix_sfl as fs
$ fs.insert_file_bulk('path/to/cruise.sfl') 
```
where `path/to/cruise.sfl` is the path of the new sfl file.


5.  Check how many rows from cruise.sfl were loaded into popcycle.db
```sh
$ sqlite3 path/to/popcycle.db
$ SELECT COUNT(*) FROM sfl;
```


### Play
1) To Filter opp, create vct and perform aggregate statistics for every evt files from the cruise and upload everything into popcycle.db, perform this 2 steps:

* Initialization step to set up both filter and gating parameters

* Then, type `> run.filter.v1('path/to/old_cruise')`

2) If you want to create the popcycle.db using existing opp files from the old cruise, perform this 2 steps:

* Initialization step to set up gating parameters

* Then, type `> run.gating.v1('path/to/old_cruise')`

3) If you want to create the popcycle.db using existing opp and vct files from the old cruise, just type:

* `> run.stats.v1('path/to/old_cruise')`
