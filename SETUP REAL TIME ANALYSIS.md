# Installation (only for OSX computer)
1. Download the .zip file of the entire popcycle repository into your computer.

2. Unzip the file

3. Open the terminal and go to the directory where popcycle is unzipped, and type:

    ```sh
    $ cd path/to/popcyle_repository
    $ Rscript setup.R
    ```

This creates all the necessary directories, the popcycle database (`popcycle.db`), and installs `popcycle` as an R package. The `setup.R` script should also install `RSQLite` and `splancs` packages if they are not already installed.

WARNINGS: The setup process creates a popcycle directory in `~/popcycle`. This is different from the popcycle repository. 

4. 




library(popcycle)
set.evt.location("~/sample-evt")
set.project.location("~/filter-demo")
set.cruise.id("foo")