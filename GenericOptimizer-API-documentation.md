This documentation page provides detailed information about the optimization methods provided by the `GenericOptimizer` service class. The class provides functionality to optimize time slots by allowing or blocking specific durations based on cost (e.g., cheapest or most expensive time slots). 

**Note**: [See an excellent tutorial on how to use Time and Duration with openHAB](https://community.openhab.org/t/working-with-date-times-in-js-scripting-ecmascript-11/138563).

# Table of Contents

- [Complete example for version 3.x](#complete-example-for-version-3x)
- [Complete example for version 4.x](#complete-example-for-version-4x)
- [allowInPieces](#allowinpieces)
- [allowPeriod](#allowperiod)
- [allowIndividualHours](#allowindividualhours)
- [blockInPieces](#blockinpieces)
- [blockPeriod](#blockperiod)
- [blockIndividualHours](#blockindividualhours)
- [allowAllRemaining](#allowallremaining)
- [blockAllRemaining](#blockallremaining)
- [Chaining the methods](#chaining-the-methods)
- [Support the development](#support-the-development)

---

# Complete example for version 3.x
All usage examples below assume that you have created the GenericOptimizer service and you have passed the prices for it like in the full example below.

```Javascript
// Load modules. Database connection parameters must be defined in config.js.
var { Influx } = require('openhab-spot-price-optimizer/influx.js');
var { GenericOptimizer } = require('openhab-spot-price-optimizer/generic-optimizer.js');

// Create services.
var influx = new Influx();
var optimizer = new GenericOptimizer();

// Optimize tomorrow.
var start = time.toZDT('00:00').plusDays(1);
var stop = start.plusDays(1);

// Read spot prices from InfluxDB and pass them for the optimizer.
prices = influx.getPoints('SpotPrice', start, stop);
optimizer.setPrices(prices);

// Read how many hours are needed from the BoilerHours item. Cast string to float.
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);

// Optimize the control points and save them to the database.
optimizer.allowPeriod(hours);
optimizer.blockAllRemaining();
var points = optimizer.getControlPoints();
influx.writePoints('BoilerControl', points);
```

# Complete example for version 4.x
All usage examples below assume that you have created the GenericOptimizer service and you have passed the prices for it like in the full example below.

```Javascript
// Load module and create service.
var { GenericOptimizer } = require('openhab-spot-price-optimizer/generic-optimizer.js');
var optimizer = new GenericOptimizer();

// Define price item and control item here.
var priceItem = items.getItem('SpotPrice');
var controlItem = items.getItem('BoilerControl'); 

// Read how many hours are needed from the BoilerHours item.
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);

// Define the optimization window here, this example optimizes tomorrow.
var start = time.toZDT('00:00').plusDays(1);
var end = start.plusDays(1);

// Read spot prices from the database and pass them to the optimizer.
var prices = priceItem.persistence.getAllStatesBetween(start, end);
optimizer.setPrices(prices);

// Optimize the control points and save them to the database.
optimizer.allowPeriod(hours);
optimizer.blockAllRemaining();
var timeseries = optimizer.getControlPoints();
controlItem.persistence.persist(timeseries);
```

# allowInPieces

Allows the cheapest individual slots, which does not have to be a consecutive period.

### Parameters
* hours (float): Total duration to allow, in number of hours.
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example without start and end constraints

The item `BoilerHours` contains value 3.25. Find cheapest slots from the entire optimization window, which do not have to be consecutive, block all remaining. 
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
optimizer.allowInPieces(hours);
optimizer.blockAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/63bc33e4-3fa6-411a-ba5e-9e200202d751)

### Usage example with start and end constraints
The item `BoilerHours` contains value 3.25. Find cheapest slots between 00:00 and 06:00 tomorrow, which do not have to be a consecutive period, block all remaining.
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
var earliestStart = time.toZDT('00:00').plusDays(1);
var latestEnd = time.toZDT('06:00').plusDays(1);
optimizer.allowInPieces(hours, earliestStart, latestEnd);
optimizer.blockAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/30bc74e3-145c-4873-b439-6ede0e002c53)

# allowPeriod

Allows the cheapest consecutive period.

### Parameters
* hours (float): Total duration to allow, in number of hours.
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example without start and end constraints

The item `BoilerHours` contains value 3.25. Find cheapest consecutive period from the entire optimization window, block all remaining. 
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
optimizer.allowPeriod(hours);
optimizer.blockAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/6a299e83-0e31-4309-86e5-23e3fca9c985)

### Usage example with start and end constraints
The item `BoilerHours` contains value 3.25. Find cheapest consecutive period between 00:00 and 06:00 tomorrow, block all remaining.
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
var earliestStart = time.toZDT('00:00').plusDays(1);
var latestEnd = time.toZDT('06:00').plusDays(1);
optimizer.allowPeriod(hours, earliestStart, latestEnd);
optimizer.blockAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/6ae493fa-76f0-45fe-be91-34e8a4f379af)

# allowIndividualHours

Allows the cheapest slots in chunks of one consecutive hour.

### Parameters
* hours (float): Total duration to allow, in number of hours.
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example without start and end constraints

The item `BoilerHours` contains value 3.25. The first slot will be 1.25h, two others will be 1h each. Block all remaining. 
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
optimizer.allowIndividualHours(hours);
optimizer.blockAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/7977c9a5-a1a7-4d08-93ad-f09ad7dd0b0b)

### Usage example with start and end constraints
The item `BoilerHours` contains value 3.25. Find cheapest hours between 00:00 and 06:00 tomorrow. The first slot will be 1.25h, two others will be 1h each. Block all remaining. 

```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
var earliestStart = time.toZDT('00:00').plusDays(1);
var latestEnd = time.toZDT('06:00').plusDays(1);
optimizer.allowIndividualHours(hours, earliestStart, latestEnd);
optimizer.blockAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/3337fe4c-4b3c-4a9f-96d4-c776661e5ca0)

# blockInPieces

Blocks the most expensive individual slots, which does not have to be a consecutive period.

### Parameters
* hours (float): Total duration to block, in number of hours.
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example without start and end constraints

The item `BoilerHours` contains value 3.25. Find most expensive slots from the entire optimization window, which does not have to be a consecutive period, allow all remaining. 
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
optimizer.blockInPieces(hours);
optimizer.allowAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/5d069170-2885-4e62-b9cf-1b0eee4fe914)

### Usage example with start and end constraints
The item `BoilerHours` contains value 4.25. Find most expensive slots between 00:00 and 06:00 tomorrow, which does not have to be a consecutive period, allow all remaining.
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
var earliestStart = time.toZDT('00:00').plusDays(1);
var latestEnd = time.toZDT('06:00').plusDays(1);
optimizer.blockInPieces(hours, earliestStart, latestEnd);
optimizer.allowAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/c5730b61-0d11-4e8e-8149-68d08fa5d120)

# blockPeriod

Blocks the most expensive consecutive period.

### Parameters
* hours (float): Total duration to block, in number of hours.
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example without start and end constraints

The item `BoilerHours` contains value 3.25. Find most expensive consecutive period from the entire optimization window, allow all remaining. 
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
optimizer.blockPeriod(hours);
optimizer.allowAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/62bddc45-47d6-4479-8baa-fe14293003a9)

### Usage example with start and end constraints
The item `BoilerHours` contains value 3.25. Find most expensive consecutive period between 00:00 and 06:00 tomorrow, allow all remaining.
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
var earliestStart = time.toZDT('00:00').plusDays(1);
var latestEnd = time.toZDT('06:00').plusDays(1);
optimizer.blockPeriod(hours, earliestStart, latestEnd);
optimizer.allowAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/46f06865-4cb5-41ad-94e8-79b26563c7c8)

# blockIndividualHours

Blocks the most expensive slots in chunks of one consecutive hour.

### Parameters
* hours (float): Total duration to block, in number of hours.
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example without start and end constraints

The item `BoilerHours` contains value 3.25. The first slot will be 1.25h, two others will be 1h each. Allow all remaining. 
```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
optimizer.blockIndividualHours(hours);
optimizer.allowAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/cd7f063a-e20d-4934-affe-af410a66314b)

### Usage example with start and end constraints
The item `BoilerHours` contains value 3.25. Find most expensive hours between 00:00 and 06:00 tomorrow. The first slot will be 1.25h, two others will be 1h each. Allow all remaining. 

```javascript
var item = items.getItem("BoilerHours");
var hours = parseFloat(item.state);
var earliestStart = time.toZDT('00:00').plusDays(1);
var latestEnd = time.toZDT('06:00').plusDays(1);
optimizer.blockIndividualHours(hours, earliestStart, latestEnd);
optimizer.allowAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/db57be4e-8297-40f5-bbb3-05922386196f)

# allowAllRemaining

Allows all remaining slots that do not have a control value (1 or 0) yet.

### Parameters
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example
See all of the block examples above, they all call allowAllRemaining at the end.

# blockAllRemaining

Blocks all remaining slots that do not have a control value (1 or 0) yet.

### Parameters
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.

### Usage example
See all of the allow examples above, they all call blockAllRemaining at the end.

# Chaining the methods
The different optimization methods can be chained. The example below allows the cheapest 2h consecutive period between 00:00-08:00, between 08:00-16:00 and 16:00 - 00:00, and finally blocks all remaining.

```javascript
var hours = 2;

var earliestStart = time.toZDT('00:00').plusDays(1);
var latestEnd = time.toZDT('08:00').plusDays(1);
optimizer.allowPeriod(hours, earliestStart, latestEnd);

earliestStart = time.toZDT('08:00').plusDays(1);
latestEnd = time.toZDT('16:00').plusDays(1);
optimizer.allowPeriod(hours, earliestStart, latestEnd);

earliestStart = time.toZDT('16:00').plusDays(1);
latestEnd = time.toZDT('00:00').plusDays(2);
optimizer.allowPeriod(hours, earliestStart, latestEnd);

optimizer.blockAllRemaining();
```
Result:
![image](https://github.com/user-attachments/assets/82200502-48d1-4f69-9d20-333c490fbd21)

This is actually how the [HeatingPeriodOptimizer](./Usage-example:-Heating-period-optimizer) works.
- It divides the day into N periods (we used 3x8h in this example)
- It calculates the heating need for each period based on the period-specific weather forecast
- It divides the heating need into flexible and non-flexible parts
- For each heating period, it finds the individual cheapest slots for the non-flexible heating need using the `allowInPieces` method, using the start and end constraints
- After all non-flexible heating needs have been allocated, it uses the `allowInPieces` method to allocate all flexible heating needs without start and end constraints
- And finally it blocks all remaining slot.
- (Additionally it has the mechanisms to avoid too short heating periods / merging two heating periods if there is too short gap between heating periods, but these are explained on the HeatingPeriodOptimizer page)

# Support the development
In addition to being home automation enthusiast, I'm also semi-professional athlete targeting the 2026 Winter Olympics in mixed doubles curling. If you like the Spot Price Optimizer and want to support our journey towards Milano-Cortina, you can do that by donating a sum of your choice to our curling club's bank account. Fundraising in Finland requires a permit, our permit number is RA/2024/1837 and the fundraising campaign will end on 16 Feb 2025.
* Kisakallio Curling Club ry (VAT ID FI30644384)
* IBAN: FI94 5280 0020 0319 02
* BIC: OKOYFIHH
* Reference number: 20006
* Message (if you can't use the reference number): openhab optimizer
