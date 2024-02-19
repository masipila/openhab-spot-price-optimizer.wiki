* [Ensure that all pre-requisites have been met.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/System-requirements-and-pre%E2%80%90requisites)
* The `openhab-spot-price-optimizer` is written in Javascript and published as a `npm` package.
* Go to the command line of your openHAB server and navigate to your openHAB `automation/js` directory.
   * If you are using openHABian opearting system image, this is `/etc/openhab/automation/js`
* **WARNING:** If you have previously added scripts to the `automation/js/node_modules` directory manually, make a backup of them.
  * `npm install` will erase all files and directories under `node_modules` which are not installed with the `npm install` command.
  * [See openHAB documentation on Javascript libraries](https://www.openhab.org/addons/automation/jsscripting/#libraries).
* Install the package with a command `npm install openhab-spot-price-optimizer`.
  * This will create a directory `openhab/conf/automation/js/node_modules` (if it does not exist already)
  * and download `openhab-spot-price-optimizer` there
* Edit the `config.js` file in the `openhab-spot-price-optimizer` directory:
  * Add your influxDB connection parameters and authentication token
  * Add your Entso-E API token and bidding zone
  * Take a backup of this configuration file and store it in a safe place. If you ever update this npm package, it will override your config.js and you need to restore your backup.
* You can now write openHAB Rules or Scripts to fetch the spot prices from Entso-E API, to fetch weather forecast from FMI API, calculate the needed amount of heating based on the weather forecast and use the optimization algorithms. See examples from separate wiki pages.
