# Introduction and general introduction to openHAB
[Introduction to openHAB Spot Price Optimizer](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Introduction-to-openHAB-Spot-Price-Optimizer)

If you are new to openHAB, it is recommended to check out these resources at openhab.org
* [Easiest way to install openHAB is to use the pre-configured openHABian image](https://www.openhab.org/docs/installation/openhabian.html)
* [Learn the key concepts of Things, Items and Channels](https://www.openhab.org/docs/concepts/#things-channels-bindings-items-and-links).

# Hardware examples: How to control devices with openHAB
openHAB Spot Price Optimizer can be used with all kinds of devices, as long as you can control them using openHAB.
- [openHAB has Bindings available for hundreds of devices](https://www.openhab.org/addons/#binding).
- [For example, Mitsubishi heat pumps can be controlled using Mitsubishi MELCloud binding](https://www.openhab.org/addons/bindings/melcloud/)

If your device in not connected online or there is no binding available to control it, it is usually possible to control them using a relay. Below are two step-by-step tutorials where openHAB runs on a Raspberry Pi which is connected to a relay board. It is worth noting that openHAB Spot Price Optimizer does not require the usage of a relay board. You could also use for example [Shelly Pro smart relays](https://www.shelly.com) using the [Shelly Binding](https://www.openhab.org/addons/bindings/shelly/).

* [Step-by-step example: Controlling a water boiler using a contactor and relay via openHAB GPIO Binding](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-water-boiler-using-a-contactor-and-relay-via-openHAB-GPIO-Binding)
* [Step-by-step example: Controlling a Nibe F1226 ground source heat pump using a relay via openHAB GPIO Binding](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-Nibe-F1226-ground-source-heat-pump-using-a-relay-via-openHAB-GPIO-Binding)