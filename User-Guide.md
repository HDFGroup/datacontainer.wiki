# Workflow

1. Download NCEP/HDF/Whatever data.
2. Run xxx python script to create HDF5 with different chunking/compression parameters and (virtual) data organization.
3. Run sort/subset science problems on HDF5 file.
4. Measure performance. 
5. If performance is not good, repeat 2-4.

# Benchmark Results

We've tested on ____ hardware platforms. The table below summarizes results.

Users can determine what would be best for their use cases (science problems).

# Demo

We've created a demo application that utilizes HDF5 models with NCEP data.

