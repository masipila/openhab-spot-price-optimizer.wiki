I use [pycaruna](https://github.com/kimmolinna/pycaruna) to fetch our actual electricity consumption and save it to the same InfluxDB as `caruna_consumption` measurement.

Grafana is an advanced visualization tool which can be installed via openHABian configuration tool if you use openHABian operating system image.

I have a Grafana dashboard where I can see the spot price average of the defined date range and see how much below our actual consumption is. The dashboard can be embedded to openHAB page as an iframe. The calculation formula here is the same as is used in [Väre Välkky](https://vare.fi/sahkosopimus/valkky-sahko/), [Helen Fiksusähkö](https://www.helen.fi/sahko/sahkosopimus/fiksusahko) and [Fortum Duo](https://www.fortum.fi/kotiasiakkaille/sahkoa-kotiin/sahkosopimukset/duo) contracts, where you have a base price but you can then affect the final price with scheduling the consumption to the cheap hours.

In the screenshot below, the market average spot price in the selected time range is 27.1 c/kWh. Our actual is 2.9 c/kWh below the market average. When the bars are pointing down, there has been a lot of consumption when the time has been below the average price and when the bars are pointing up, there has been consumption when the price has been above the average price.

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/8a19057d-9ba8-4efc-8adf-590941b21057)

Query for the average spot price, change the visualization to "Stat":

```
from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => (r["_measurement"] == "spot_price"))
  |> filter(fn: (r) => (r["_field"] == "value"))
  |> mean()
```

Query for the consumption factor ("kulutusvaikutus"), visualize as "Stat"

```
avg_price =from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => (r["_measurement"] == "spot_price"))
  |> filter(fn: (r) => (r["_field"] == "value"))
  |> mean()
  |> findColumn(fn: (key) => key._measurement == "spot_price", column: "_value") 

total_consumption =from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => (r["_measurement"] == "caruna_consumption"))
  |> filter(fn: (r) => (r["_field"] == "value"))
  |> sum()
  |> findColumn(fn: (key) => key._measurement == "caruna_consumption", column: "_value")

caruna_consumption = from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_measurement"] == "caruna_consumption" and r["_field"] == "value")

spot_price = from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_measurement"] == "spot_price" and r["_field"] == "value")

join(tables:{caruna_consumption:caruna_consumption, spot_price:spot_price}, on:["_time"])
  |> map(fn:(r) => ({
      time: r._time,
      _value: ((r._value_spot_price - avg_price[0]) * r._value_caruna_consumption) / total_consumption[0], 
    })
  )
  |> sum()
```

Query for the bar chart, visualize as Time Series, bar chart:

```
avg_price =from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => (r["_measurement"] == "spot_price"))
  |> filter(fn: (r) => (r["_field"] == "value"))
  |> mean()
  |> findColumn(fn: (key) => key._measurement == "spot_price", column: "_value") 

total_consumption =from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => (r["_measurement"] == "caruna_consumption"))
  |> filter(fn: (r) => (r["_field"] == "value"))
  |> sum()
  |> findColumn(fn: (key) => key._measurement == "caruna_consumption", column: "_value")

caruna_consumption = from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_measurement"] == "caruna_consumption" and r["_field"] == "value")

spot_price = from(bucket: "openhab")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_measurement"] == "spot_price" and r["_field"] == "value")

join(tables:{caruna_consumption:caruna_consumption, spot_price:spot_price}, on:["_time"])
  |> map(fn:(r) => ({
      time: r._time,
      Kulutusvaikutus: ((r._value_spot_price - avg_price[0]) * r._value_caruna_consumption) / total_consumption[0], 
    })
)
```