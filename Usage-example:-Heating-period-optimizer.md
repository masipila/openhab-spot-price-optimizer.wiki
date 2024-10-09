This documentation page gives an example how to use the HeatingPeriodOptimizer class of the openhab-spot-price-optimizer to optimize the heating of a house. This is an advanced and highly configurable optimization algorithm introduced in the version 3.0.0.

Optimizing the heating of the house has multiple objectives, which need to be balanced:
* Optimizing the heating to the cheapest time of the day
* Ensuring that the house won't cool too much during the day
* Additionally, you might want to minimize the number of compressor starts if you have an on/off ground source heat pump.

# Conceptual description of the optimization steps
Let's use 20 December 2023 as an example day. In the figure below, the blue area represents total electricity price (spot price + tariff) and the green line presents the temperature in the weather forecast.

The algorithm first divides the day into **heating periods** and calculates the **heating needs** for each period based on a **heating curve**, which defines how many hours the heating needs to be ON on different temperatures. In this example, we divide the day into 4 x 6h heating periods and use a heating curve defined by two points:
* When the average temperature of the day is -25, heating needs to be ON for 24 hours per day
* When the average temperature of the day is 13, heating needs to be ON for 0 hours per day.

![image](https://github.com/user-attachments/assets/08ec5a25-e903-4dd1-bc31-3d11d1b861fa)
