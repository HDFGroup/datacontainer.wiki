# Local vs. Hyrax vs. THREDDS

The Summary.py script was used for testing. THREDDS was slower than local access but much faster than Hyrax. 
EnableCF doesn't make big difference because the aggregated file is not a valid HDF-EOS5 file.

|Chunk / Compression|Local|Hyrax 1.12 (EnableCF=true)|Hyrax 1.13 (EnableCF=true)|Hyrax 1.13 (EnableCF=false)|THREDDS|
|-------------------|-----|--------------------------|--------------------------|---------------------------|-------|
|None|	146.5	|3297.1	|1583.7|	1561.6	|961.2|
|1x72x144 / gzip9|	317.6	|8575.8	|8300.5|17371.8	|1264.1|
|25x20x20 / gzip9|	4131.0	|13946.5|12519.0|21709.4|6936.8|