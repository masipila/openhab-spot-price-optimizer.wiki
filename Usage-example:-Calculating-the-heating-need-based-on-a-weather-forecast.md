_**This documentation page is related to the deprecated PeakPeriodOptimizer. The currently recommended HeatingPeriodOptimizer calculates the heating needs dynamically and the Items and Rules described on this page are no longer needed with HeatingPeriodOptimizer.**_

Heating of a house is dependent to the outside temperature. The colder it is outside, the more heating will be needed.

This example shows how to calculate how much heating is needed based on the weather forecast. The result will be stored to an item call `HeatingHours` so that this value can then be used in other Rules which do the actual heating optimization.

Every building is different, so the _heating curve_ needs to be determined based on experimental observations.

# Pre-requisites
* You have created an Item called `HeatingHours`
  * [You can check instructions from another example](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-PeakPeriodOptimizer-%E2%80%90-Optimizing-heating-of-the-house)
* [Fetching of weather forecast is working and the result is stored as a time series](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Fetching-weather-forecast-from-Finnish-Meteorology-Insititute-(FMI)-API)
  * Note: the weather forecast can be fetched from whatever service provider, it does not have to be FMI.
 
# Create a Rule 'CalculateHeatingHours'
* This rule will read the weather forecast from your Influx database and calculate how many hours of heating will be needed tomorrow
* Schedule this Rule to be triggered in the afternoon
* The rule will update the `HeatingHours` item.

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/eeadee1e-2db8-460c-bd56-bb0117b9da3e)

## Inline script action for the rule
```Javascript
// Load modules. Database connection parameters must be defined in config.js.
Influx = require('openhab-spot-price-optimizer/influx.js');
HeatingCalculator = require('openhab-spot-price-optimizer/heating-calculator.js');

// Create objects.
influx = new Influx.Influx();
heatingCalculator = new HeatingCalculator.HeatingCalculator();

//If the script is called after 14.00, read tomorrow's forecast from the database. Otherwise for today.
start = time.toZDT('00:00');
if (time.toZDT().isBetweenTimes('14:00', '23:59')) {
  start = start.plusDays(1);    
}
stop = start.plusDays(1);
forecast = influx.getPoints('FMIForecastTemperature', start, stop);
heatingCalculator.setForecast(forecast);

// Calculate average temperature.
averageTemperature = heatingCalculator.calculateAverageTemperature();

// Calculate the number of required heating hours using a linear curve.
// Adjust the two points to be suitable for your house.
curve = [
  {"temperature": -25, "hours": 24},
  {"temperature": 10, "hours": 2}
];
hours = heatingCalculator.calculateHeatingHoursLinear(curve, averageTemperature);

// Failsafe: Only update the HeatingHours item if weather forecast was available.
if (hours != null) {
  // Add more hours if there is a significant temperature drop during the day.
  hours += heatingCalculator.calculateTemperatureDropCompensation();

  item = items.getItem("HeatingHours");
  item.sendCommand(hours);
}
```
# Notes
It's perfectly fine if you wish to use some other Binding to fetch the weather forecast from a provider of your choice. The script above can easily be modified so that you read the average temperature from the Item provided by the Binding you use. As long as you can set the averageTemperature variable to contain the value from the correct Item, you can calculate the number of needed heating hours with this line in the script above.

```Javascript
hours = heatingCalculator.calculateHeatingHoursLinear(curve, averageTemperature);
```

Every house is different and requires different amount of heating on different temperatures. The `HeatingCalculator` class uses a linear curve to calculate the number of heating hours on different temperatures.
* You can for example let the heating run on the device's normal logic and observe how many hours it was ON on different outside temperatures.
* You can then use these observation points and use for example [Omnicalculator.com](https://www.omnicalculator.com/math/line-equation-from-two-points) to see how the curve looks like. Use temperature as the X parameter and hours as the Y parameter. Then check from the curve what is the outside temperature where you will need 24 hours of heating and what is the temperature where you don't need heating anymore.
* In the example above, there will always be at least 2 hours. This is because the ground source heat pump also heats domestic hot water.  

The example script above reads the `FMIForecastTemperature` from the database and calculates the average temperature from that. If your house is on a windy place you might want to use the [wind chill compensated temperature](https://en.wikipedia.org/wiki/Wind_chill#North_American_and_United_Kingdom_wind_chill_index) ("feels like" temperature) instead of the temperature.
* [FMI weather forecast example](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Fetching-weather-forecast-from-Finnish-Meteorology-Insititute-(FMI)-API) has an example how to calculate it and save it as `FMIForecastWindChillTemp`.

The end of the script above includes a temperature drop compensation which adds more heating hours if there is a big drop in the temperature during the day. If there is a temperature drop of N degres, N/2 heating hours will be returned as a compensation, rounded up. If you don't want to include this compensation in your calculations, remove the corresponding line from the inline script.
