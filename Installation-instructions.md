# Important notice about the fundamental difference between versions 3.x and 4.x
Versions 3.x and 4.x of openHAB Spot Price Optimizer have a fundamental difference which must be understood before updating from 3.x to 4.x
* Version 3.x has a capability to fetch weather forecast from the (FMI) Finnish Meteorology Institute's API and to fetch spot prices from Entso-E API. The reason for this is that when the solution was originally developed in 2022, openHAB did not support persisting timeseries data with future timestamps. To overcome this limitation, version 3.x completely bypasses the openHAB persistence layer and interacts directly with the InfluxDB.
* openHAB version 4.2 introduced support to persist timeseries with future timestamps which allows openHAB Bindings to store forecasts as a proper timeseries. Thanks to this great improvement, version 4.x of openHAB Spot Price Optimizer can now focus solely on optimization algorithms and leave the fetching of spot prices and weather forecasts to Bindings which are dedicated just for that purpose. You can use your favorite Binding as long as they persist the weather forecast and spot price data as a proper `forecast` timeseries.
  * [FMI Weather Binding](https://www.openhab.org/addons/bindings/fmiweather/) is known to work with this solution and provides data for Scandinavia but as mentioned, any weather forecast binding which persists the data as a proper `forecast` timeseries will work.
  * [Entso-E Binding](https://next.openhab.org/addons/bindings/entsoe/) included in the upcoming openHAB 4.3.0 is known to work with this solution but as mentioned, any binding which persists the price data as a proper `forecast` timeseries will work.

# Installation instructions for completely new installs 
The following instructions will install version 4.x of openHAB Spot Price Optimizer. You can install version 3.x if you prefer to do so but be aware that it is considered deprecated. This means in practice that I will support 3.x with bugfixes until openHAB 4.4.0 or openHAB 5.0.0 is released (whichever comes first) but all new features will only go to version 4.x of openHAB Spot Price Optimizer.  

* [Ensure that all pre-requisites have been met.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/System-requirements-and-pre%E2%80%90requisites)
* The `openhab-spot-price-optimizer` is written in Javascript and published as a `npm` package.
* Go to the command line of your openHAB server and navigate to your openHAB `automation/js` directory.
   * If you are using openHABian opearting system image, this is `/etc/openhab/automation/js`
* Install the package with a command `npm install openhab-spot-price-optimizer@4`
   * **WARNING:** If you have previously added scripts to the `automation/js/node_modules` directory manually, make a backup of them before `npm install` as it will will erase all files and directories under `node_modules` which are not installed with the `npm install` command.
   * This will create a directory `automation/js/node_modules` (if it does not exist already) and automatically download the latest version of `openhab-spot-price-optimizer` there
* You can now write openHAB Rules or Scripts to calculate the needed amount of heating based on the weather forecast and use the optimization algorithms. See examples from separate wiki pages.

# Update instructions from 2.x or 3.x to 4.x
* Go to the command line of your openHAB server and navigate to your openHAB `automation/js/node_modules/openhab-spot-price-optimizer` directory.
   * If you are using openHABian operating system image, this is `/etc/openhab/automation/js/node_modules/openhab-spot-price-optimizer`
* Take a backup of your `config.js` configuration file and save it outside of `/etc/openhab/automation/js`, for example your home directory.
  * You won't need this file with 4.x anymore but it's good to have it available if you need to return to previous version.
* Go to `automation/js` directory
* If you are upgrading from version 2.0.x to version 3:
    * Update the module to version 3 with command `npm install openhab-spot-price-optimizer@3`
* If you are upgrading from version 3.0.x to version 4:
    * Update the module to version 4 with command `npm install openhab-spot-price-optimizer@4`
* If you are updating a patch release, for example from 3.0.0 to 3.0.1 or from 4.0.0 to 4.0.1:
    * Update the module the latest version with command `npm update openhab-spot-price-optimizer`
* Version 3.x only:
  * Restore your configuration file `config.js` to `automation/js/node_modules/openhab-spot-price-optimizer/config.js`
  * Version 4.x does not have this file anymore so it does not need to be restored. Entso-E token is configured to the Entso-E Binding and Influx DB connection parameters to openHAB persistence service settings.
* Version 3.x:
  * Go to Settings / Rules on your openHAB installation. Re-save all Rules that use openhab-spot-price-optimizer to refresh openHAB javascript cache.
* Version 4.x:
  * Your Rules need several changes. See the separate instructions below.
* Test your rules and check your openHAB logs.

# Instructions when upgrading to version 4.x
As mentioned above, version 4.x has fundamental changes compared to the previous versions. Here is the overview of the changes that you need to perform after you have installed the new npm package.
* Install and configure Entso-E binding (or any other Binding that provides price data) and verify it is working properly
* Install and configure FMI Weather binding (or any other Binding that provides weather data) and verify it is working properly
* Disable or remove the FetchSpotPrices Rule
* Disable or remove the FetchWeatherForecast Rule
* Modify all your optimization Rules
* Modify all your controller Rules

