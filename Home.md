Welcome to the popcycle wiki!


Experiments:
Using thompson_1 cruise (smaller than previous cruise, total opp = 12,655,723
run on jeremy's desktop (faster than machine that will be used during cruise)

|                 | insert (in tuples/second) | fetch file (select * from t where file = 'name') (in seconds) |
|-----------------|---------------------------|---------------------------------------------------------------|
| no indexes      |          68857.45         |                            2.05s                              |
| index on (file) |          63341.8          |                            0.05s                              |

Using tokyo 1 cruise (total opp = ??)
run on jeremy's desktop (faster than machine that will be used during cruise)

|                 | insert (in tuples/second) | fetch file (select * from t where file = 'name') (in seconds) |
|-----------------|---------------------------|---------------------------------------------------------------|
| no indexes      |          45053.39         |                             ~30s                              |
| index on (file) |                           |                                                               |