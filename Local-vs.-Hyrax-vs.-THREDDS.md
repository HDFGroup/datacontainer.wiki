Test data is a concatenated GSSTF NCEP3 HDF5 data. Dataset shape is 7501x720x1440.

Test instance is he.xxlarge.

The access pattern is reading 1x720x1440 and computing summary (min, max, stddev).

The summary_local.py and summary_hyrax.py script was used for testing. 

The result is run time only. Dataset, server, client all reside on the same machine. Unit is seconds. OSDC has been upgraded between Hyrax 1.12 test and Hyrax 1.13 test.

Hyrax 1.13 (EnableCF=false) test was performed in the order of None, 1x72x144, and 25x20x20. Hyrax 1.13 (EnableCF=true) test was performed in the reverse order. 

THREDDS was slower than local access but much faster than Hyrax. 
EnableCF should not make big difference because the aggregated file is not a valid HDF-EOS5 file. However, performance was bad when Chunk/Compression was used for EnableCF=false.

|Chunk / Compression|Local|Hyrax 1.12 (EnableCF=true)|Hyrax 1.13 (EnableCF=true)|Hyrax 1.13 (EnableCF=false)|THREDDS|h5serv|
|-------------------|-----|--------------------------|--------------------------|---------------------------|-------|------|
|None|	146.5	|3297.1	|1583.7|	1561.6	|961.2|2470.8|
|1x72x144 / gzip9|	317.6	|8575.8	|8300.5|17371.8	|1264.1|3498.3|
|25x20x20 / gzip9|	4131.0	|13946.5|12519.0|21709.4|6936.8|8862.5|
