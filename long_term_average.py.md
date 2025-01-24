This tool computes the average of the historical run. The input are the NetCDF files downloaded with [`download_ewds.py`](https://github.com/casadoj/SotCin2024/wiki/download_ewds.py).

## Usage

```txt
usage: python long_term_average.py [-h] -i PATH -v VAR [-s START] [-e END]

Compute the average value of a variable in the specified study period of the GloFAS4 historical run.

options:
  -h, --help
                          show this help message and exit
  -i PATH, --input PATH
                          path where the input NetCDF files are saved
  -v VAR, --var VAR
                          variable to be analysed:
                            dis24: river discharge in the last 24 hours (m3/s)
                            rowe:  runoff water equivalent (km/m2)
                            sd:    snow depth water equivalent (km/m2)
                            swir:  soil wetness index (-)
  -s START, --start START
                          start date (format: YYYY-MM-DD). Default is 1991-01-01
  -e END, --end END
                          end date (format: YYYY-MM-DD). Default is 2020-12-31
```