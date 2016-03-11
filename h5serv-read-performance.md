Tests of h5serv performance with varying number of clients.

Test data is a concatenated GSSTF NCEP3 HDF5 data. Dataset shape is 7501x720x1440.
All test runs are reported in seconds.

Tests were run on the Open Science Data Cloud Griffin cluster.
The HDF Server ran on on a he.xxlarge instance type (48GB RAM, 16 VCPU).
The test driver ran on a m1.small (2GB RAM, 1 VCPU) as well as the engine nodes.

The access pattern is reading 1x720x1440 and computing summary (min, max, stddev).

The summary_h5serv_par.py script was used for testing.  This script uses ipython parallel to create 1, 2, 4, 8,
16, or 32 engines, and then request each engine calculate summary statistics over a partition of slices in the dataset.  The test driver collates results from the engines and outputs summary statistics for each slice.

 
Comparative results of:
* local access - script running on a he.xxlarge instance using h5py to directly access local files  
* Hyrax - Hyrax 1.12 running on a he.xxlarge accessing local files with client running remotely
* h5serv - h5serv 0.1.dev running on a he.xxlarge instance accessing local files with one client running remotely 

Tests were run against:
* No compression/no chunking - NCEP3 dataset using contiguous layout - file size: 122GB
* gzip9 compression/1x72x144 chunking - file size: 46GB
* gzip9 compression/25x20x20 chunking - file size: 48GB

The first two layouts corresponding with the access pattern of the test driver (getting hyperslab [n,:,:] for n between 0 and 7501.  The third layout was not as well suited for our test case, but has the best all around performance if that data is accessed with a different orthogonality. 

|Chunk / Compression|None   | 1x72x144/gzip9  | 25x20x20/gzip9  |
|-------------------|-----|--------------------------|--------------------------| 
|Local   |  146.5  |  317.6 | 4,131.0 |
|Hyrax   |3,297.1  |8,575.8 |13,946.5 | 
|h5serv  |2,470.8  |3,498.3 | 8,862.5 | 

For h5serv we investigated performance as the number of clients was increased.  As the number of engine nodes was increased, performance improved initially, but quickly reached a point of
diminishing returns. Conclusion is that beyond 2 nodes the server became the bottleneck and adding more clients 
didn't significantly increase performance. Going from 16 nodes to 32 actually saw a slight decrease in performance for compressed files.

|Chunk / Compression|None   | 1x72x144/gzip9  | 25x20x20/gzip9  |
|-------------------|-----|--------------------------|--------------------------| 
| 1 Node   | 2,470.8 | 3,498.3 | 8,862.5 |
| 2 Nodes  | 1,355.4 | 2,670.0 | 7,061.1|
| 4 Nodes  | 1,159.7 | 2,253.4 | 6,631.2 |
| 8 Nodes  | 1,024.2 |  2,029.9| 6,141.0| 
| 16 Nodes |  950.5  | 1,625.9 | 5,789.9 | 
| 32 Nodes |  939.0  | 1,798.3 | 5,850.5  |  