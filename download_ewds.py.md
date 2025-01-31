This tool allows to download the GloFASv4 long-term run simulation from the Early Warning Data Store. The results will be saved in a specific folder for the variable of interest, with one NetCDF file per year.

## The Climate Data Store API

To download data from the Early Warning Data Store (EWDS), you need to install first the API of the Climate Data Store (CDS):

```txt
pip install "cdsapi>=0.7.4"
```

or

```txt
conda install conda-forge::cdsapi
```

You also need a [CDS account](https://cds.climate.copernicus.eu/). Once you have an account and you're logged in, this [link](https://ewds.climate.copernicus.eu/how-to-api) will show you two lines of code like these:

```txt
url: https://ewds.climate.copernicus.eu/api
key: xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Copy those two lines and create a file named _.cdsapirc_:

* If you're using **Linux**, the file must be saved in _$HOME/.cdsapirc_.
* If you're using **Windows**, the file must be saved in _C:\Users\\<USERNAME>\\.cdsapirc_.

## Usage

```txt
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
                            dis24: river discharge in the last 24 hours (m3/s)
                            rowe:  runoff water equivalent (km/m2)
                            sd:    snow depth water equivalent (km/m2)
                            swir:  soil wetness index (-)
  -s START, --start START
                          start year for data download. Default is 1979
  -e END, --end END
                          end year for data download. Default is the last year
```