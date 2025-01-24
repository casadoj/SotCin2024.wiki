This script computes the monthly time series averaged over the Globe for the specified variable.

## Usage

```txt
usage: python monthly_timeseries.py [-h] -i PATH [-v VAR] [-s START] [-e END]

Compute the monthly time series global average.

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
                          Default is 'rowe'
  -s START, --start START
                          start date (format: YYYY-MM-DD). Default is 1979-01-01
  -e END, --end END
                          end date (format: YYYY-MM-DD). Default is 2024-12-31
```