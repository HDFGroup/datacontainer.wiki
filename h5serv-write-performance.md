# h5serv read/write performance

Results of testing h5serv for writing then reading data.

Test data was created on the fly by using the numpy ndarray rand function to create three dimensional 
datasets of random data (64 bit floats in the range [0.0, 1.0]).  Test data was creating in dimensions 
of 64x64x64, 128x128x128, 256x256x256, and 512x512x512.  Corresponding sizes of the datasets were
2M, 16M, 128M, and 1G.

Tests were run on the Open Science Data Cloud Griffin cluster.
The HDF Server ran on on a he.xxlarge instance type (48GB RAM, 16 VCPU).
The test driver ran on a m1.small (2GB RAM, 1 VCPU) .

The access pattern is reading 1xnxn and computing summary (min, max, stddev).

The write_h5serv.py script was used for initializing the test data and submitting to h5serv.  
The read_h5serv.py script reads the data files from the server and outputs summary statistics for each slice.

Results were compared between using h5py with local HDF5 files vs. using h5serv and transmitting JSON data across
the network vs using h5serv and transmitting binary (base64 encoded) data across the network.  Times below
are in seconds.
  
|Cube side| slice size  | total size  | write h5py  | write json | read json | write binary | read binary |
|---------|-------------|-------------|-------------|------------|-----------|--------------|-------------| 
| 64      |  32K        |    2M       |       0.355 |     2.471  |    2.711  |    1.672     |     1.883   |
| 128     | 128K        |   16M       |       0.435 |    11.310  |   12.761  |    3.319     |     3.325   |
| 256     | 512K        |  128M       |       0.977 |    58.009  |   64.813  |   12.901     |     8.011   |
| 512     |   2M        |    1G       |      25.111 |   370.270  |  431.823  |   73.161     |    34.685   |

## Conclusions

* Writing to h5serv across the network was 3x slower than writing to local files using h5py.  A more meaningful comparison would be using h5py to write to files on a NFS drive, but the Griffin cluster does not have NFS access.

* Using the binary read/write feature of h5serv was approx 5x faster than using JSON for encoding data to be transmitted.

* By using h5serv, clients can run analytics on large datasets even when the data size is larger than the host memory or local disk.

* Write throughput was ~14MB/s (compared with ~30MB/s for scp across nodes in the cluster).

* Read throughput was ~30MB/s which is the approx limit for network transfer speed in the cluster.

  