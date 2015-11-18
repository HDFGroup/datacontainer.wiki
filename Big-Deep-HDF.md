
HDF5 is a flexible data container that can boost your scientific research by shortening time for data preparation, access, and query.

This study demonstrates that how you can re-organize and _engineer_ your HDF5 to get maximum data analysis performance for your big (TB) collection of HDF data.

 
# Chunking

Determining optimal chunk size depends on many parameters - data access pattern, memory size, and disk I/O characteristics. Therefore, it needs a lot of engineering effort but there are good heuristics [1,2].

You can compute chunk size using the https://github.com/HDFGroup/datacontainer/blob/master/lib/chunking.py Python code. For example, you can calculate NCEP dataset's chunking size like below: 
```
import chunking
# chunking.unidata_chunk([720, 1440]) // doesn't work for 2D data.
chunking.h5py_chunk([720, 1440], [720, 1440], 4)
```
We used 720, 1440 because NCEP's dataset has size of [720][1440] with float32 (= size 4). The above code will return:
```
(45, 180)
```

For Unidata chunking heuristic, we used 1, 720, 1440 because it works only for 3D dataset. It returned
```
(22, 46)
```


To simulate different chunk size efficiently, you can try [h5repack](https://www.hdfgroup.org/HDF5/Tutor/cmdtooledit.html) and [h5perf_serial](https://www.hdfgroup.org/HDF5/doc/RM/Tools/h5perf_serial.htm) which are command line tools. Unfortunately, there is no easy to use GUI tool that can change chunk parameters, benchmark performance, and visualize result.  

# Compression

It is counter-intuitive that compression can improve performance because compression/decompression will take some CPU time. However, compression can reduce I/O size and if I/O is bottleneck (e.g., slow network / disk compared to CPU) compression can boost the overall performance of your data analytics.

Compression in HDF5 utilizes filter plug-in for custom compression methods. 

## Blosc Filter

If you look at blosc_filter.c, you will find that the first 4 slots are reserved. 
```
   if(nelements < 4) nelements = 4;  /* First 4 slots reserved. */
```  
You can repack with Blosc filter like below:
```
h5repack -L -l CHUNK=45x180 -f UD=32001,2,4,8 ~/TES-Aura_L3-CH4_r0000010410_F01_07.he5 test.he5
```
Blosc filter is sensitive to the parameters after 32001. For example, if you provide 1,4,8, it will throw an error.

# Splitting

It is possible to split datasets in one file into multiple files. For example, you can use h5copy to copy only one dataset from original file and create a new file that has only that dataset. 

```
(py34)ubuntu@test2:~$ h5copy -v  -i GSSTF_NCEP.3.1992.05.29.he5 -s '/HDF\
EOS/GRIDS/NCEP/Data Fields/Tair_2m' -o GSSTF_NCEP.3.1992.05.29.tair.he5 \
-d 'Tair_2m'
Copying file <GSSTF_NCEP.3.1992.05.29.he5> and object </HDFEOS/GRIDS/NCE\
P/Data Fields/Tair_2m> to file <GSSTF_NCEP.3.1992.05.29.tair.he5> and ob\
ject <Tair_2m>
```
From the above example, the original 16M file becomes 4M copied file. For netCDF-4 files that are based on HDF5, you can also use ncks from NCO.

# Other Container that uses HDF5

Any intermediate results from manipulating HDF5 data can be re-stored in HDF5. Here are two possibilities:

## MATLAB

MATLAB store data in MAT file format that is based on HDF5 [3] because of its outstanding performance. For example, loading a medical imaging stored in HDF5 is 10x faster than DICOM. According [5],

>Version 7.3 MAT-files use an HDF5-based format that stores data in compressed chunks. The time required to load 
>part of a variable from a Version 7.3 MAT-file depends on how that data is stored across one or more chunks. Each 
>chunk that contains any portion of the data you want to load must be fully uncompressed to access the data. 
>Rechunking your data can improve the performance of the load operation. To rechunk data, use the 
>HDF5 command-line tools, which are part of the HDF5 distribution.

Unfortunately, MathWorks doesn't disclose what chunking and compression heuristic they use in saving data in .mat file. The above statement is quite confusing. From our understanding, MATLAB doesn't use either chunking or compression in .mat file.
```
h5dump -pH Abdo.mat 
HDF5 "Abdo.mat" {
GROUP "/" {
   DATASET "X" {
      DATATYPE  H5T_STD_U16LE
      DATASPACE  SIMPLE { ( 256, 256 ) / ( 256, 256 ) }
      STORAGE_LAYOUT {
         CONTIGUOUS
         SIZE 131072
         OFFSET 1912
      }
      FILTERS {
         NONE
      }
      FILLVALUE {
         FILL_TIME H5D_FILL_TIME_IFSET
         VALUE  0
      }
      ALLOCATION_TIME {
         H5D_ALLOC_TIME_LATE
      }
   }
}
}
```
It seems that MATLAB asks users to chunk and compress data to improve performance. 
However, good thing is that you can integrate MapReduce framework [4] and measure its performance really easily with MATLAB. 

## PyTable

PyTable uses blosc compression, which is known to be very fast. In addition, it allows you to query data in SQL style. PyTable is particularly useful for saving results from clusters. To install PyTable on *ipcontroller* instance, issue the following commands.

```
export HDF5_DIR=/home/ubuntu/anaconda/envs/py34/
pip install tables
```


# References
1. http://www.unidata.ucar.edu/blogs/developer/en/entry/chunking_data_choosing_shapes
2. http://www.pytables.org/usersguide/optimization.html
3. http://stackoverflow.com/questions/4950630/matlab-differences-between-mat-versions
4. http://www.mathworks.com/help/matlab/ref/mapreduce.html#outputarg_outds
5. http://www.mathworks.com/help/matlab/import_export/mat-file-versions.html