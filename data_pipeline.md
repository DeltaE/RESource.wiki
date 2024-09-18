# 1.  Cutout with ERA5

* A cutout is the basis for this work and associated calculations. The cutout can be said as a geospatial clipper that will be used to download the timeseries weather and climate data from open-source/publicly accessable dataset. 

* We are using [atlite](https://atlite.readthedocs.io/en/master/index.html) to create the cutout and also to download the [ERA5](https://www.ecmwf.int/en/forecasts/dataset/ecmwf-reanalysis-v5#:~:text=ERA5%20is%20the%20fifth%20generation,Service%20(C3S)%20at%20ECMWF.) data for the cutout.

* The cutout will be created in the directory and file specified by the relative path inside __data/Cutout_ERA5__ directory. If a cutout at the given location already exists, then this command will simply load the cutout again. If the cutout does not yet exist, it will create the directory and a new to-be-created cutout.

* The cutout will be saved as a NetCDF (__.nc__) file. NetCDF is a file format often used for storing large scientific data sets that often involves timeseries data, especially in the fields of climate and weather research.

* In this analysis, we are downloading ERA5 data on-demand for the __BC region cutout__ . But atlite does also work with other datasources.

* Summary information:
```
<Cutout "BC_2021">
 x = -139.25 ⟷ -112.25, dx = 0.25`
 y = 45.25 ⟷ 60.25, dy = 0.25`
 time = 2021-01-01 ⟷ 2021-12-31, dt = H`
 module = era5`
 prepared_features = ['height', 'wind', 'influx', 'temperature', 'runoff']
```
Please go through [this documentation](https://atlite.readthedocs.io/en/master/examples/create_cutout.html) and example usage of cutout to learn further.

 > Note : Before the data can be downloaded from ERA5, it has to be processed by CDS servers, this might take a while depending on the volume of data requested. This only works if you have in before

For linux users, please proceed as follows:
***

Steps to install the Copernicus Climate Data Store cdsapi package at your __local Linux/WSL__ (sourced from > [Registered and setup your CDS API key as described](https://cds.climate.copernicus.eu/api-how-to))

1. [Register](https://cds.climate.copernicus.eu/user/register) __>__ [login](https://cds.climate.copernicus.eu/user/login) __>__ 
Click [Install the CDS API key](https://cds.climate.copernicus.eu/api-how-to#install-the-cds-api-key) __>__  Copy __URL and API key__.

2. We have to write the URL +API key to ".cdsapirc" file stored in your Linux home. 
> * Open a terminal. Navigate to your home directory by running:
```
cd ~
```
>* Use a text editor to open or create the _.cdsapirc_ file. If you can't find the file create it with ```echo .cdsapirc``` 

>* To write on the _.cdsapirc_ file you can use _nano_ text editor:
```
nano .cdsapirc
```
>* Paste the URL+ API KEY that you copied from https://cds.climate.copernicus.eu/api-how-to#install-the-cds-api-key.
>* Save with "__Ctrl+O__" and exit.

2. [Install the CDS API client](https://cds.climate.copernicus.eu/api-how-to#install-the-cds-api-client). You can use `pip` to install the client.
```
pip install cdsapi
```

Now your datapipeline to create the ERA5 Cutout is set.

Example: [Use the CDS API client for data access](https://cds.climate.copernicus.eu/api-how-to#use-the-cds-api-client-for-data-access)

# 2. Boundary from GADM

* [GADM](https://gadm.org/), the Database of Global Administrative Areas, is a high-resolution database of country administrative areas, with a goal of "all countries, at all levels, at any time period.