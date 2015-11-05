# Workflow
1. Download NCEP/HDF/Whatever data.
2. Run xxx python script to create HDF5 with different chunking/compression parameters and (virtual) data organization.
3. Run common science problems (e.g., sort/subset/calculate min or max) on the HDF5 file from 2.
4. Measure performance. 
5. If performance is not good, repeat 2-4.

# Installation
If you have an access to OSDC, an OSDC instance (Amazon EC2 image) is already created. Utilize it. 
If you want to duplicate the software stack, use docker. 
If docker is not available, install the following softwares:

# Usage


# Benchmark Results

We've tested on ____ hardware platforms. The table below summarizes results.

Users can determine what would be best for their use cases (science problems).

# Demo

We've created a demo application that utilizes HDF5 models with NCEP data.

