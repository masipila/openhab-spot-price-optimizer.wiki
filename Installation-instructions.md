# Important notice about the fundamental difference between versions 3.x and 4.x
Versions 3.x and 4.x have a fundamental difference which must be understood.
* Version 3.x has a capability to fetch weather forecast from the (FMI) Finnish Meteorology Institute's API and to fetch spot prices from Entso-E API. The reason for this is that when the solution was originally developed, openHAB did not support persisting timeseries data with future timestamps. So version 3.x bypasses the openHAB persistence layer completely and interacts directly with the HTTP API provided by InfluxDB.
* Version 4.x has dropped these capabilities and is expecting that you have persisted the weather forecast and spot prices with your favorite Bindings. The only requirement for these bindings is that they must persist the data as a proper `forecast` timeseries.
  * [FMI Weather Binding](https://www.openhab.org/addons/bindings/fmiweather/) is known to work with this solution and provides data for Scandinavia but as mentioned, any weather forecast binding which persists the data as a proper `forecast` timeseries will work.
  * [Entso-E Binding](https://next.openhab.org/addons/bindings/entsoe/) included in the upcoming openHAB 4.3.0 is known to work with this solution but as mentioned, any binding which persists the price data as a proper `forecast` timeseries will work.

# Installation instructions for new installs
* [Ensure that all pre-requisites have been met.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/System-requirements-and-pre%E2%80%90requisites)
* The `openhab-spot-price-optimizer` is written in Javascript and published as a `npm` package.
* Go to the command line of your openHAB server and navigate to your openHAB `automation/js` directory.
   * If you are using openHABian opearting system image, this is `/etc/openhab/automation/js`
* Install the package with a command `npm install openhab-spot-price-optimizer`
   * **WARNING:** If you have previously added scripts to the `automation/js/node_modules` directory manually, make a backup of them before `npm install` as it will will erase all files and directories under `node_modules` which are not installed with the `npm install` command.
   * This will create a directory `automation/js/node_modules` (if it does not exist already) and automatically download the latest version of `openhab-spot-price-optimizer` there
* Edit the `config.js` file in the `openhab-spot-price-optimizer` directory:
  * Add your influxDB connection parameters and authentication token
  * Add your Entso-E API token and bidding zone
  * Take a backup of this configuration file and store it in a safe place. If you ever update this npm package, it will override your config.js and you need to restore your backup.
* You can now write openHAB Rules or Scripts to fetch the spot prices from Entso-E API, to fetch weather forecast from FMI API, calculate the needed amount of heating based on the weather forecast and use the optimization algorithms. See examples from separate wiki pages.

# Update instructions
* Go to the command line of your openHAB server and navigate to your openHAB `automation/js/node_modules/openhab-spot-price-optimizer` directory.
   * If you are using openHABian opearting system image, this is `/etc/openhab/automation/js/node_modules/openhab-spot-price-optimizer`
* Take a backup of your `config.js` configuration file and save it outside of `/etc/openhab/automation/js`, for example your home directory.
* Go to `automation/js` directory
* If you are upgrading from version 2.0.x to version 3:
    * Update the module to version 3 with command `npm install openhab-spot-price-optimizer@3`
* If you are updating a patch release, for example from 3.0.0 to 3.0.1:
    * Update the module the latest version with command `npm update openhab-spot-price-optimizer`
* Restore your configuration file `config.js` to `automation/js/node_modules/openhab-spot-price-optimizer/config.js`
* Go to Settings / Rules on your openHAB installation. Re-save all Rules that use openhab-spot-price-optimizer to refresh openHAB javascript cache.
* Test your rules and check your openHAB logs.