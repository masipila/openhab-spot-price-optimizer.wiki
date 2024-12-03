# Important notice about the fundamental difference between versions 3.x and 4.x
Versions 3.x and 4.x of openHAB Spot Price Optimizer have a fundamental difference which must be understood before updating from 3.x to 4.x
* Version 3.x has a capability to fetch weather forecast from the (FMI) Finnish Meteorology Institute's API and to fetch spot prices from Entso-E API. The reason for this is that when the solution was originally developed in 2022, openHAB did not support persisting timeseries data with future timestamps. To overcome this limitation, version 3.x completely bypasses the openHAB persistence layer and interacts directly with the InfluxDB.
* openHAB version 4.2 introduced support to persist timeseries with future timestamps which allows openHAB Bindings to store forecasts as a proper timeseries. Thanks to this great improvement, version 4.x of openHAB Spot Price Optimizer can now focus solely on optimization algorithms and leave the fetching of spot prices and weather forecasts to Bindings which are dedicated just for that purpose. You can use your favorite Binding as long as they persist the weather forecast and spot price data as a proper `forecast` timeseries.
  * [FMI Weather Binding](https://www.openhab.org/addons/bindings/fmiweather/) is known to work with this solution and provides data for Scandinavia but as mentioned, any weather forecast binding which persists the data as a proper `forecast` timeseries will work.
  * [Entso-E Binding](https://next.openhab.org/addons/bindings/entsoe/) included in the upcoming openHAB 4.3.0 is known to work with this solution but as mentioned, any binding which persists the price data as a proper `forecast` timeseries will work.
* openHAB Spot Price Optimizer 3.x is considered deprecated and will be supported with bugfixes until 31.7.2025. All new features will only go to version 4.x of openHAB Spot Price Optimizer.

# Installation instructions for completely new installs 
The following instructions will install version 4.x of openHAB Spot Price Optimizer. You can install version 3.x if you prefer to do so but be aware that it is considered deprecated.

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
* Take a backup of your `config.js` configuration file and save it outside of `/etc/openhab/automation/js`, for example your home directory. You won't need this file with 4.x anymore but it's good to have it available if you need to return to previous version.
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
* Go to Settings / Rules on your openHAB installation. Re-save all Rules that use openhab-spot-price-optimizer to refresh openHAB javascript cache.
  * Note that when upgrading to version 4.x, your Rules need several changes. See the separate instructions below.
* Test your rules and check your openHAB logs.

# Instructions when upgrading to version 4.x
As mentioned above, version 4.x has fundamental changes compared to the previous versions. Below you will find a list of tasks you need to perform after you have installed the new npm package.

## Pause all your controller Rules
* You have one or more *controller rules* which are running every 15 minutes / every hour and which toggle your devices ON or OFF
* Pause all these rules so that they are not getting triggered in the middle of your update process.

## Disable / remove the `FetchSpotPrices` Rule
* openHAB Spot Price Optimizer 2.x and 3.x had a rule `FetchSpotPrices` which called the Entso-E API to fetch spot prices.
* Since this task is now delegated to the Entso-E Binding (or some other price binding), this old rule needs to be removed or at least disabled. Version 4.x does not have entsoe.js which this Rule was using.
* Once you have completed your upgrade process, remove the Rule permanently so that you won't accidentally activate it.

## Disable / remove the `FetchWeatherForecast` Rule
* openHAB Spot Price Optimizer 2.x and 3.x had a rule `FetchWeatherForecast` which called the FMI API to fetch weather forecast.
* Since this task is now delegated to the weather Bindings, this old rule needs to be removed or at least disabled. Version 4.x does not have fmi.js which this Rule was using.
* Once you have completed your upgrade process, remove the Rule permanently so that you won't accidentally activate it.

## Install and configure Entso-E binding, re-create the SpotPrice item.
* _Note that Entso-E Binding is included from openHAB 4.3.0 onwards which is scheduled to be released on 15 December 2024. It is available already in the 4.3.0 Milestone 4 pre-release for testing purposes. It is recommended to wait for the official openHAB 4.3.0 release for production environments._ 
* You need to copy the Entso-E security token from your old `config.js` file to the Entso-E binding settings.
* You previously had an Item called `SpotPrice`. The name of the item can obviously be different if you previously used some other name. Delete this Item and re-create it from the spot price Channel of the Entso-E Binding. (Deleting the old Item does not delete previously stored data from your database, it only removes it from openHAB, so this is a safe operation to do).
* [See a separate documentation page on how to install and configure Entso-E Binding](https://github.com/masipila/openhab-spot-price-optimizer/wiki/4.x-%E2%80%90-Electricity-prices-with-openHAB-Bindings)
* Important: Double check that you configure the persistence strategy `forecast` for your `SpotPrice` Item, details are described on the documentation page!
* Verify that the binding works as expected before proceeding to the next step.
* Entso-E binding has a configuration option to specify how many days of history you want to load. Make sure to use at least 1 day here. See considerations for existing data below.

## Install and configure FMI Weather binding, re-create the weather forecast items.
* You previously had an Item called `FMIForecastTemperature`. The name of the item can obviously be different if you previously used some other name. Delete this Item and re-create it from the Channel of the weather binding as discussed in the separate documentation page linked below. (Deleting the Item does not delete previously stored data from your database, it only removes it from openHAB, so this is a safe operation to do).
* [See a separate documentation page on how to install and configure FMI Weather Binding](https://github.com/masipila/openhab-spot-price-optimizer/wiki/4.x-%E2%80%90-Weather-forecast-with-openHAB-Bindings)
* Important: Double check that you have configured the persistence strategy `forecast` for your weather forecast items, details are described on the documentation page!
* Verify that the binding works as expected before proceeding to the next step.

## Add all control point items and price items to the `forecast` persistence strategy
* By now you should already have a `forecast` persistence strategy for your SpotPrice and weather forecast Items.`
* Add all your control point items (such as `BoilerControl`, `HeatPumpCompressorControl`) to this `forecast` persistence strategy. 
* If you're using the `TariffCalculator` to calculate distribution price and total price, also add those Items to the `forecast` persistence strategy.
* Having the `forecast` persistence strategy is required because the optimization algorithms will prepare a control point timeseries with timestamps in the future. openHAB persistence service will store them correctly only if the persistence strategy is set as `forecast`. If your charts show data only until the current moment but not to the future, it's an indication that you're missing this step.
* Also make sure that these items (price items, weather forecast items, control point items) do not have any other persistence strategies such as `everyChange` or `everyUpdate` because those would result in additional records being saved to your database. If you're seeing narrow spikes in your Chart page instead of the normal bar charts, it's an indication that you're missing this step.
* [Detailed instructions how to set the persistence strategy can be found in the usage example documentation.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/4.x-%E2%80%90-Usage-example:-Generic-Optimizer-%E2%80%90-heating-domestic-hot-water-during-the-cheapest-hours-of-the-day#configure-the-persistence-strategy-of-your-control-item)

## Modify all your optimization Rules
* All your optimization rules need small modifications since we are now interacting with openHAB persistence layer instead of using the `influx.js` service which was bypassing the openHAB persistence layer in versions 2.x and 3.x
* First take a backup of your old script actions to a text file so that you can compare what you had before.
* Carefully examine the documentation examples for version 4.x and compare those to your current Rule scripts 
  * [Usage example for GenericOptimizer](./4.x-%E2%80%90-Usage-example:-Generic-Optimizer-%E2%80%90-heating-domestic-hot-water-during-the-cheapest-hours-of-the-day)
  * [Usage example for HeatingPeriodOptimizer](./4.x-‐-Usage-example:-Heating-period-optimizer)

### Key changes in the scripts
1. Remove references to `Influx` service.

2. Prices are now read directly from openHAB persistence service like this:
 
```Javascript
// Define the optimization window
var start = time.toZDT('00:00').plusDays(1);
var end = start.plusDays(1);

// Define price item and read prices from openHAB persistence service
var priceItem = items.getItem('SpotPrice');
var prices = priceItem.persistence.getAllStatesBetween(start, end);
````

3. At the end of the Rule, the `GenericOptimizer` returns a timeseries of control points, which can be saved to the database like this:
```Javascript
// Get control points from the GenericOptimizer service
var timeseries = optimizer.getControlPoints();

// Define your control item and save the control points to the database
var controlItem = items.getItem('BoilerControl'); 
controlItem.persistence.persist(timeseries);
```

4. Also notice that the Rules need a delay. Examples are provided on the documentation pages linked above. The background for this is that the optimization Rules are triggered as soon as the Entso-E binding fires the `prices-received` trigger channel. At this time, the openHAB process that writes the prices to your database is most probably not yet completed, so the optimization Rules do not yet have the price data available.

## Considerations for existing data
* As stated above, deleting the `SpotPrice` Item and re-creating it from the Entso-E binding does not delete the existing data in your database.
* The fact that the previous version of openHAB Spot Price Optimizer used a 15 minute resolution for storing the prices and Entso-E binding provides the data in 60 minute resolution has one gotcha for countries which are on Eastern European time zone. Countries in EET get the price for the hour of 00:00 - 01:00 every day so you have the first hour of the day with 15 minute time resolution and all the new data will be on 60 minute time resolution.
  * In the Entso-E binding settings, define the `Historic Data` parameter to contain a value of at least 1 day. This will overwrite today's 15 minute resolution prices with 60 minute prices, which means that everything will work as expected when you run the optimizations.
  * If you had used the `TariffCalculator` to calculate the distribution price and total price, the same thing applies there, your `TotalPrice` item has existing data for the first hour of the day with 15 minute resolution. Run your distribution price calculation and total price calculation rule once with `var start = time.toZDT(00:00);` which means (starting) midnight of today, and your distribution and total price for today will be overwritten with 60 minute time resolution and all optimizations will work as expected.

## Modify your chart configuration
If you have [created a Chart page that visualizes the price data together with your control points](./UI-example:-Chart-with-spot-prices,-temperature-and-control-points), the chart needs small adjustments.

**Change step-line from `middle` to `end`**
![image](https://github.com/user-attachments/assets/2477c039-acad-4ef0-8c9a-8e845fb3556a)

* The resolution of the price data will be 60 minutes in most countries whereas the resolution of your control points remain as 15 minutes
* Previously the step-line for prices was configured so that the point is in the `middle` of the line as illustrated in the screenshot above
* Now the step-line for prices need to be `end` of the line so that the prices and control points will be displayed correctly.
* The change needs to be done in the YAML code of your chart page, the screenshot below highlights the line which needs to be changed.

![image](https://github.com/user-attachments/assets/6805d379-ffc1-44e7-973c-d0476212618f)

**Apply the new settings introduced in openHAB 4.3.0**
* In the chart configuration, click "Configure series" for each time series that you have in your chart
* Enable advance settings, and ensure that _Don't include boundary_ and _Don't include Item state_ are enabled
* If you have multiple persistence services running (such as InfluxDB and RRD4j), ensure that your chart is rendering the data from the InfluxDB persistence service.
* Screenshot below highlights these configuration options.
![image](https://github.com/user-attachments/assets/e49509ea-d01c-4ba8-a053-a5b2a309f699)

(Note that openHAB will render the price data so that the last price point is at 23:00. Previously the price points for 23:15, 23:30 and 23:45 were present as well so they were displayed but now that the price resolution is 60 minutes, the price point of 23:00 is the last one of the day and thus that is the last point that will be displayed.)

# Support the development
In addition to being home automation enthusiast, I'm also semi-professional athlete targeting the 2026 Winter Olympics in mixed doubles curling. If you like the Spot Price Optimizer and want to support our journey towards Milano-Cortina, you can do that by donating a sum of your choice to our curling club's bank account. Fundraising in Finland requires a permit, our permit number is RA/2024/1837.

* Kisakallio Curling Club ry (VAT ID FI30644384)
* IBAN: FI94 5280 0020 0319 02
* BIC: OKOYFIHH
* Reference number: 20006
* Message (if you can't use the reference number): openhab optimizer