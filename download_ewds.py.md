This tool allows to download the GloFASv4 long-term run simulation from the Early Warning Data Store. The results will be saved in a specific folder for the variable of interest, with one NetCDF file per year.

## Usage

```Python
usage: python download_ewds.py [-h] -p PATH -v VAR [-s START] [-e END]

Download the GloFAS4 historical simulation from the Early Warning Data Store.
The filter is based on the variable and the start and end of the period of interest.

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
                            * swir:   soil wetness index (-)
  -s START, --start START
                          start year for data download. Default is 1979
  -e END, --end END
                          end year for data download. Default is the last year
```