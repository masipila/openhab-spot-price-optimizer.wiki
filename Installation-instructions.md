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

If you are upgrading from version 2.0.x to version 3:

* Update the module to version 3 with command `npm install openhab-spot-price-optimizer@3`

If you are updating a patch release, for example from 3.0.0 to 3.0.1:

* Update the module the latest version with command `npm update`

Restore your configuration file and refresh openHAB javascript cache:
* Restore your configuration file `config.js` to `automation/js/node_modules/openhab-spot-price-optimizer/config.js`
* Go to Settings / Rules on your openHAB installation. Re-save all Rules that use openhab-spot-price-optimizer to refresh openHAB javascript cache.
* Test your rules and check your openHAB logs.