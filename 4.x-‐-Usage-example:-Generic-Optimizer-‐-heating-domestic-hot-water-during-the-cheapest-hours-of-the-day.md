This page gives an example how to use the `GenericOptimizer` class of the `openhab-spot-price-optimizer` module.

As the name suggests, the `GenericOptimizer` algorithms are generic and can be used for many different use cases such as water boilers or charging electric vehicles. This page shows how to find given number of cheapest hours of the day to heat the domestic hot water [with a water boiler that can be controlled with openHAB](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-water-boiler-using-a-contactor-and-relay-via-openHAB-GPIO-Binding). [Further examples can be found on separate documentation page.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/GenericOptimizer-API-documentation)

**WARNING:** Do not try to optimize the heating of domestic hot water too agressively.
* The boiler should always have enough hours to reach the thermostate max temperature.
* Legionella bacteria reproduces in temperatures between 20 - 45 ° celcius.
* In Finland, there is a law that the water temperature in the boiler must always be at least 55 ° celcius to ensure that legionella bacteria will die.

# Pre-requisites
* The boiler can be controlled with an openHAB Item.
  * The rest of this tutorial assumes you can control your boiler with an item called ```BoilerPower```.
  * [See example how to control boiler via openHAB](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-water-boiler-using-a-contactor-and-relay-via-openHAB-GPIO-Binding)
* Spot prices are available in your database
  * [Version 3.x: See how to fetch spot prices from Entso-E API](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Fetch-spot-prices-from-Entso%E2%80%90E-API)
  * [Version 4.x: See how to use the Entso-E Binding](https://github.com/masipila/openhab-spot-price-optimizer/wiki/4.x-%E2%80%90-Electricity-prices-with-openHAB-Bindings)
 
# Create two new Items

## Create an Item 'BoilerHours'
* In order to optimize the heating of domestic hot water, our optimizing script needs to know how many hours the boiler needs to be ON to reach its thermostate max temperature.
* We don't want to hard code this number to our script, so let's create an Item `BoilerHours` which we can easily update with an user interface widget.
* The type of this Item must be Number
* [See an example of a Control parameters page which shows how this value can be easily changed](https://github.com/masipila/openhab-spot-price-optimizer/wiki/UI-example:-Control-parameters-page)

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/fc0e1cdc-dc44-4dc5-a0b4-55c07342fd65)

## Create an item 'BoilerControl'
* The rule below optimizes when the boiler should heat water and writes `BoilerControl` _control points_ timeseries to our database.
* The type of this Item must be Number
* [See an example of control point visualization chart](https://github.com/masipila/openhab-spot-price-optimizer/wiki/UI-example:-Chart-with-spot-prices,-temperature-and-control-points)

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/7cecdf15-0978-456e-bf7d-d274fc271f30)

# Create a Rule 'BoilerOptimizer' to calculate the control points
* This rule will create _control points_ for each 15 minute period of the day
* Control point value 1 means the power supply will be ON during and value 0 means that power supply will be OFF.
* This Rule will be triggered whenever the Item `BoilerHours` changes.
* We will also configure this Rule to be run after the spot prices have been fetched.

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/54faa316-2981-4112-b7bf-9f1a3a91e4d5)

## Version 3.x: Inline script action for the rule
**Important** This script works only on version 3.x of openHAB Spot Price Optimizer. See separate script for version 4.x of openHAB Spot Price Optimizer.
* The following rule first reads the SpotPrice values from midnight to midnight
* It then reads how many hours the boiler needs to be ON from the `BoilerHours` item
* It then finds the cheapest consecutive period for this many hours.
* All remaining hours will be blocked.
* Finally, the control points will be saved to InfluxDB as `BoilerControl`.

```Javascript
// Load modules. Database connection parameters must be defined in config.js.
var { Influx } = require('openhab-spot-price-optimizer/influx.js');
var { GenericOptimizer } = require('openhab-spot-price-optimizer/generic-optimizer.js');

// Create services.
var influx = new Influx();
var optimizer = new GenericOptimizer();

//If the script is called after 14.00, optimize tomorrow. Otherwise optimize today.
var start = time.toZDT('00:00');
if (time.toZDT().isBetweenTimes('14:00', '23:59')) {
  start = start.plusDays(1);    
}
var stop = start.plusDays(1);

// Read spot prices from InfluxDB and pass them for the optimizer.
var prices = influx.getPoints('SpotPrice', start, stop);
optimizer.setPrices(prices);

// Read how many hours are needed from the BoilerHours item.
var item = items.getItem("BoilerHours");
var hours = Math.round(item.state);

// Optimize the control points and save them to the database.
optimizer.allowPeriod(hours);
optimizer.blockAllRemaining();
var points = optimizer.getControlPoints();
influx.writePoints('BoilerControl', points);
```

## Version 4.x: Inline script action for the rule
**Important** This script works only on version 4.x of openHAB Spot Price Optimizer.
* The optimization window is defined to be tomorrow (from midnight to midnight)
* It reads how many hours the boiler needs to be ON from the `BoilerHours` item
* It then reads the `SpotPrice` prices from openHAB persistence service for the defined optimization window.
* It then uses `GenericOptimizer` service to find the cheapest consecutive period for this many hours.
* And then blocks all remaining hours.
* Finally, the control points will be saved to `BoilerControl` item in openHAB persistence service.

```Javascript
// Load module and create service.
var { GenericOptimizer } = require('openhab-spot-price-optimizer/generic-optimizer.js');
var optimizer = new GenericOptimizer();

// Define price item and control item here.
var priceItem = items.getItem('SpotPrice');
var controlItem = items.getItem('BoilerControl'); 

// Define the optimization window here, this example optimizes tomorrow.
var start = time.toZDT('00:00').plusDays(1);
var end = start.plusDays(1);

// Read how many hours are needed from the BoilerHours item.
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);

// Read spot prices from the database and pass them to the optimizer.
var prices = priceItem.persistence.getAllStatesBetween(start, end);
optimizer.setPrices(prices);

// Optimize the control points and save them to the database.
optimizer.allowPeriod(hours);
optimizer.blockAllRemaining();
var timeseries = optimizer.getControlPoints();
controlItem.persistence.persist(timeseries);
```

# List of all optimization algorithms provided by GenericOptimizer
[The `GenericOptimizer` optimizing class provides several optimization methods, which are documented with usage examples on a separate wiki page.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/GenericOptimizer-API-documentation)

## Invoke this Rule also after the spot prices have been fetched
- The rule was defined to be run every time after the item `BoilerHours` changes. But what if this value is kept unchanged day after a day, what triggers this Rule to be executed?
- The solution differs between versions 3.x and 4.x. of openHAB Spot Price Optimizer.

**In version 3.x**, the solution is to modify the previously created `FetchSpotPrices` Rule so that we execute the `BoilerOptimizer` rule as an additional action immediately after the spot prices have been fetched.
  - Go to edit the previously created `FetchSpotPrices` Rule and add the additional action as illustrated in the picture below.
![fetch-spot-price-execute-boiler-optimization](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/3a296b16-2b64-40f6-9d49-edc1db59be41)

**In version 4.x**, the solution depends which Binding you use to fetch spot prices. The Entso-E Binding has a Channel which is triggered when new prices have been fetched. (If you're using some other Binding, you can also use time based trigger to run the rule for example at 15:00.)
- Edit the `BoilerOptimizer` Rule which you just created above
- Add a second trigger and select `Thing event`
- Select the Thing `Day-ahead prices` and select `prices-received` as the channel that triggers the Rule as illustrated in the screenshot below.

![image](https://github.com/user-attachments/assets/8f758f0f-2883-4b5c-ad96-05b427e6ad0a)

# Create a Rule 'BoilerController' to toggle the boiler ON and OFF
* This rule will run every 15 minutes and turn the boiler ON or OFF based on the current control point
* If the boiler is currently OFF and the current control point is 1, the boiler will be turned ON and vice versa.

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/662c6716-6189-451c-971e-2fa081a87136)

## Version 3.x: Inline script action for the rule
```Javascript
// Load modules. Database connection parameters must be defined in config.js.
var { Influx } = require('openhab-spot-price-optimizer/influx.js');

// Create services.
var influx = new Influx();

// Read the control value for the current hour from the database.
var control = influx.getCurrentControl('BoilerControl');

// BoilerPower: Send the commands if state change is needed.
var BoilerPower = items.getItem("BoilerPower");
if (BoilerPower.state == "ON" && control == 0) {
  console.log("BoilerPower: Send OFF")
  BoilerPower.sendCommand('OFF');
}
else if (BoilerPower.state == "OFF" && control == 1) {
  console.log("BoilerPower: Send OFF")
  BoilerPower.sendCommand('ON');
}
else {
  console.log("BoilerPower: No state change needed")  
}
```

# 3.x: Script for deleting control points
When developing your solution and experimenting, you might want to delete points from your Influx database. The script below can be used for that.

```Javascript
// Load modules. Database connection parameters must be defined in config.js.
var { Influx } = require('openhab-spot-price-optimizer/influx.js');

// Create services.
var influx = new Influx();

// Delete BoilerControl points for today.
var start = time.toZDT('00:00');
var stop = start.plusDays(1);
influx.deletePoints('BoilerControl', start, stop);
```
