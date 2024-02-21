# Introduction and general introduction to openHAB
* [Introduction to openHAB Spot Price Optimizer](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Introduction-to-openHAB-Spot-Price-Optimizer)

***

# Hardware examples: How to control devices with openHAB
openHAB Spot Price Optimizer can be used with all kinds of devices, as long as you can control them using openHAB.
* [openHAB has Bindings available for hundreds of devices](https://www.openhab.org/addons/#binding).
* [For example, Mitsubishi heat pumps can be controlled using Mitsubishi MELCloud binding](https://www.openhab.org/addons/bindings/melcloud/)

If your device in not connected online or there is no binding available to control it, it is usually possible to control them using a relay.
* [Step-by-step example: Controlling a water boiler using a contactor and relay via openHAB GPIO Binding](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-water-boiler-using-a-contactor-and-relay-via-openHAB-GPIO-Binding)
* [Step-by-step example: Controlling a Nibe F1226 ground source heat pump using a relay via openHAB GPIO Binding](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-Nibe-F1226-ground-source-heat-pump-using-a-relay-via-openHAB-GPIO-Binding)
* It is worth noting that openHAB Spot Price Optimizer does not require the usage of a relay board. You could also use for example [Shelly Pro smart relays](https://www.shelly.com) using the [Shelly Binding](https://www.openhab.org/addons/bindings/shelly/).

***

# System requirements and installation instructions
* [openHAB Spot Price Optimizer system requirements and pre-requisites](https://github.com/masipila/openhab-spot-price-optimizer/wiki/System-requirements-and-pre%E2%80%90requisites)
* [Installation instructions](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Installation-instructions)

***

# Usage examples
The openHAB Spot Price Optimizer has currently two different optimization classes: `GenericOptimizer` and `PeakPeriodOptimizer`. 

Additionally, there are classes for fetching the spot prices from Entso-E API, for fetching weather forecast from FMI API and for calculating how much heating is needed based on the weather forecast.

## Fetching spot prices, weather forecast and calculating how much heating is needed
* [Fetch spot prices from Entso-E API and save them to InfluxDB](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Fetch-spot-prices-from-Entso%E2%80%90E-API)
* [Fetch weather forecast from FMI API and save it to InfluxDB](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Fetching-weather-forecast-from-Finnish-Meteorology-Insititute-(FMI)-API)
* [Calculate how much heating is needed based on weather forecast](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Calculating-the-heating-need-based-on-a-weather-forecast)

## GenericOptimizer and PeakPeriodOptimizer usage examples
* [GenericOptimizer usage example: Calculate control points for a boiler to heat domestic hot water](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Generic-Optimizer-%E2%80%90-heating-domestic-hot-water-during-the-cheapest-hours-of-the-day)
* [PeakPeriodOptimizer usage example: Calculate control points for a heating a house](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-PeakPeriodOptimizer-%E2%80%90-Optimizing-heating-of-the-house)

## Failsafe considerations
* [Failsafe considerations](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Failsafe-considerations)

***

# User interface examples
* [UI example: Chart with spot prices, temperature and control points](https://github.com/masipila/openhab-spot-price-optimizer/wiki/UI-example:-Chart-with-spot-prices,-temperature-and-control-points)
* [UI example: Control parameters page](https://github.com/masipila/openhab-spot-price-optimizer/wiki/UI-example:-Control-parameters-page)
* [UI example: Add current states to the Overview page](https://github.com/masipila/openhab-spot-price-optimizer/wiki/UI-example:-Add-current-states-to-the-Overview-page)