Tests of h5serv performance with varying number of clients.

Test data is a concatenated GSSTF NCEP3 HDF5 data. Dataset shape is 7501x720x1440.

Tests were run on the Open Science Data Cloud Griffin cluster.
The HDF Server ran on on a h5.xxlarge instance type (48GB RAM, 16 VCPU).
The test driver ran on a m1.small (2GB RAM, 1 VCPU) as well as the engine nodes.

The access pattern is reading 1x720x1440 and computing summary (min, max, stddev).

The summary_h5serv_par.py script was used for testing.  This script uses ipython parallel to create 1, 2, 4, 8,
16, or 32 engines, and then request each engine calculate summary statistics over a selection of slices in the dataset. 

 
Comparative results of local access (script using h5py to directly access file) vs.
Hyrax 1.12 (client and server running on different machines) vs. h5serv with one node:

|Chunk / Compression|Local | Hyrax 1.12 | h5serv|
|-------------------|-----|--------------------------|--------------------------|---------------------------|-------|
|None|	146.5	|3,297.1	|2,470.8|
|25x20x20 / gzip9|	4,131.0	|13,946.5|8,862.5| 
