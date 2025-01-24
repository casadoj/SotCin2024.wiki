This tool allows to download the GloFASv4 long-term run simulation from the Early Warning Data Store. The results will be saved in a specific folder for the variable of interest, with one NetCDF file per year.

## Usage

```Python
usage: python downloa_ewds.py [-h] -i INPUT -m MASK -s STATISTIC -o OUTPUT -a AREA [-W]

Utility to compute catchment statistics from (multiple) NetCDF files.
The mask map is a NetCDF file with values in the area of interest and NaN elsewhere.
The area map is optional and accounts for varying pixel area with latitude.

options:
  -h, --help
                          show this help message and exit
  -p PATH, --path PATH
                          base path where the data will be saved
  -v VAR, --var VAR
                          variable to be downloaded:
                            * dis24: river discharge in the last 24 hours (m3/s)
                            * rowe:  runoff water equivalent (km/m2)
                            * sd:    snow depth water equivalent (km/m2)
                            * swi:   soil wetness index (-)
  -s START, --start START
                          start year for data download
  -e END, --end END
                          end year for data download
```