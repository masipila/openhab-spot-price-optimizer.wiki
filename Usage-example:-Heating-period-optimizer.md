This documentation page gives an example how to use the HeatingPeriodOptimizer class of the openhab-spot-price-optimizer to optimize the heating of a house. This is an advanced and highly configurable optimization algorithm introduced in the version 3.0.0.

Optimizing the heating of the house has multiple objectives, which need to be balanced:
* Optimizing the heating to the cheapest time of the day
* Ensuring that the house won't cool too much during the day
* Additionally, you might want to minimize the number of compressor starts if you have an on/off ground source heat pump.

# Conceptual description of the optimization steps
Let's use 12 January 2024 as an example day. In the figure below, the blue area represents total electricity price (spot price + tariff) and the green line presents the temperature in the weather forecast. The yellow bars represent the result of the heating optimization. As you can see, there is quite steep temperature drop from -4 to -18 degrees during the day.

![image](https://github.com/user-attachments/assets/d5d7f4ab-38be-451c-94a0-9963de2365b7)

The algorithm first divides the day into **heating periods** and calculates the **heating needs** for each period based on a **heating curve**, which defines how many hours the heating needs to be ON on different temperatures. In this example, we divide the day into 4 x 6h heating periods and use a heating curve defined by two points:
* When the average temperature of the day is -25, heating needs to be ON for 24 hours per day
* When the average temperature of the day is 13, heating needs to be ON for 0 hours per day.



