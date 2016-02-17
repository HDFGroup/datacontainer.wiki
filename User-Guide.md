This is under construction and mainly for developers at this point. 

# Workflow
1. Download terra bytes of NASA HDF data.
2. Run xxx python script to create HDF5 with different chunking/compression parameters and (virtual) data organization.
3. Run common science problems (e.g., sort/subset/calculate min or max) on the HDF5 file from 2.
4. Measure performance. 
5. If performance is not good, repeat 2-4.

Unfortunately, HDF5 doesn't provide any tool for step 3. You need to create your own script in Python/MATLAB/IDL/etc.

# Installation

## OSDC
If you have an access to [OSDC](https://www.opensciencedatacloud.org) [1], an OSDC instance (Amazon EC2 Ubuntu Linux image) is already created.
Please read [tips](https://github.com/HDFGroup/datacontainer/blob/master/docs/osdc_tips.rst) if you haven't used OSDC before.
That will be the easiest way to duplicate our study results.
The instance has only 5G of free space under /.

OSDC also has large set of public Earth data which includes ASTER/MODIS.
There are at least 3,978,431 HDF4 files.
The public data can be downloaded via rsync or UDR. 
UDR requires openssl library and header to compile it. 

`sudo apt-get install libssl-dev`

However, OSDC is not ready for udr yet.
The udr is already installed on ~ubuntu/bin for future use. 


## Hardware Requirement
1. 8-core CPU
2. 24G RAM
3. 1PB of Disk Space
4. 50 MB/s network speed between Ubuntu image instance and Ceph (S3) storage.

### Software Requirement
If you want to duplicate the software stack used in OSDC instance, use docker.
If docker is not available, install the following softwares manually 
 
1. The latest hdf5-1.10.x with virtual layer and SWMR support
2. h5py-
3. etc.


# Usage

The jobs directory contains usage examples. Jobs that take long time can be shortened by running multiple instances via [nova](https://www.opensciencedatacloud.org/support/commandline.html). You can [run](https://github.com/HDFGroup/datacontainer/blob/master/util/run_engine.sh) up to 160 instances in OSDC. 

## Data products Tested

We've downloaded the following data products. 

|Format  |Product   |# of files|Location            |
|--------|----------|----------|--------------------|
|HDF-EOS5|GSSTF NCEP|7850      |s3://hdfdata/ncep3/ |
|netCDF4 |CORTAD    |8         |s3://hdfdata/cortad/|

The following HDF4 products are used for other data container study teams. Some of them are available from OSDC public data. 
* MERRA
* TRMM
* [MODIS](https://www.opensciencedatacloud.org/publicdata/modis/)



## Searching for points matching criteria

Scientists need to ingest data that are only relevant to their research. 
[Filtering](https://www.safaribooksonline.com/library/view/mapreduce-design-patterns/9781449341954/ch03.html) is very common pattern in MapReduce. 

* Input: Lat, Lon, Dataset value greater/less than X.
* Output: A list of file names that contain the matching values. Files that have _FillValue should not be returned.
* Script: 

## Taking time slices and converting them into time series at a global scale

* Input: Time range
* Output: HDF5 file that aggregated datasets over the input time range
* Script: 

## Detecting anomaly and computing average/min/max/stdev from the actual time series. 

* Input: 
* Output:
* Script: summary.py

## Computing pairwise similarity between different climate variables

This cartesian product pattern is very expensive O(n^2) and memory intensive.

## Sorting all data


## Combining results from multiple jobs

Scientists need to compare different climate models on the same data.

# Benchmark Results

Although results can vary depending on what cloud configuration and software stacks used, we tried our best to get the objective results. 

The interesting part of this project is that data preparation time also counts and matters. Other teams of this study project investigates Hadoop, SciSpark, SciDB, etc. and all of them require some pre-processing of original HDF data. This means, no matter how fast your data analytics run it is useless if pre-processing requires too much effort with enormous time. 

We've tested on ____ hardware platforms. The table below summarizes results.

## Data Ingestion

### Time
|Task  |Instance   | Time |Data |Note                                         |
|------|---------- |------|-----|---------------------------------------------|
|Repack| m1.small 2GB 1 VCPU  10GB Disk  | 20m  |NCEP | year 1992 (365 files) / gzip=9 chunk=45x180 |
|Repack| m1.small 2GB 1 VCPU  10GB Disk  | 6h  |NCEP | 7850 files / gzip=9 chunk=22x46 |  
|Repack| m1.small 2GB 1 VCPU  10GB Disk  | 22h  |NCEP | 7850 files / szip=8,NN chunk=45x180 |   
|Repack| m1.small 2GB 1 VCPU  10GB Disk  | 22h  |NCEP | 7850 files / mafisc=1,0 chunk=45x180 |   
|Repack| m1.small 2GB 1 VCPU  10GB Disk  | 4h 40m |NCEP | 7850 files / blosc=2,2,4 chunk=45x180 |   

Szip and mafisc repacking were done on two instances simultaneously. It seems that network bandwidth to/from OSDC Ceph storage is shared among instances. 

### Storage


### Memory
This metric measures the maximum allowable data chunk in memory normalized by the amount of main memory available. 


## Data Preparation/Preporcessing

## Data Analysis

|Date  |Time   | Filter  |	   Dataset |	 Compression	|Chunking	|Platform	|Machine|	   Nodes  |	Runtime(s3)|	Runtime(filter)	Output|
|----|----|----|----|----|----|----|----|----|----|----|
|2015-11-03| 07:14|   Summary.py	|NCEP3	| None	  |      None	|    OSDC    |    m3.xlarge | 1  |      >2h |     11m48s |    s3://hdftest/ncep_summary_out_m3.xlarge.txt|
|2015-11-16| 06:59 |  Summary.py  | NCEP3   | None    |       None     |   OSDC   |     m1.small  | 50   |    >?    |       0m7s    |       s3://hdftest/ncep_summary_out_m1_c50.txt|

### Local vs. Hyrax vs. THREDDS

The Summary.py script was used for testing. THREDDS was slower than local access but much faster than Hyrax. 
EnableCF doesn't make big difference because the aggregated file is not a valid HDF-EOS5 file.

|Chunk / Compression|Local|Hyrax 1.12 (EnableCF=true)|Hyrax 1.13 (EnableCF=true)|Hyrax 1.13 (EnableCF=false)|THREDDS|
|-------------------|-----|--------------------------|--------------------------|---------------------------|-------|
|None|	146.5	|3297.1	|1583.7|	1561.6	|961.2|
|1x72x144 / gzip9|	317.6	|8575.8	|8300.5|17371.8	|1264.1|
|25x20x20 / gzip9|	4131.0	|13946.5|12519.0|21709.4|6936.8|

## Result reporting

Users can determine what would be best for their use cases (science problems).

# Demo Application

We've created a El Nino anomaly detection demo application that utilizes HDF5 models with NCEP data.

# References
1. http://www.cse.buffalo.edu/faculty/tkosar/datacloud2012/papers/datacloud2012_paper_1.pdf
2. http://wr.informatik.uni-hamburg.de/research/projects/icomex/mafisc