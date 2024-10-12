# GenericOptimizer class API documentation

This document provides detailed information about the methods available in the `GenericOptimizer` class. The class provides functionality to optimize time slots by allowing or blocking specific durations based on cost (e.g., cheapest or most expensive time slots). 

**Note**: [See an excellent tutorial on how to use Time and Duration with openHAB](https://community.openhab.org/t/working-with-date-times-in-js-scripting-ecmascript-11/138563).

# Table of Contents

- [allowInPieces](#allowinpieces)
- [blockInPieces](#blockinpieces)
- [allowPeriod](#allowperiod)
- [blockPeriod](#blockperiod)
- [allowAllRemaining](#allowallremaining)
- [blockAllRemaining](#blockallremaining)
- [allowIndividualHours](#allowindividualhours)
- [blockIndividualHours](#blockindividualhours)
- [optimizeInPieces](#optimizeinpieces)
- [optimizePeriod](#optimizeperiod)

---

# allowInPieces

Allows the cheapest individual slots.

Wrapper function for `optimizeInPieces`.

Input parameter is taken as a number (instead of a `Duration`) so that it's easier to pass the value from an Item.

## Syntax

```javascript
allowInPieces(hours, startConstraint = null, endConstraint = null)
```
## Parameters
* hours (float): Total duration to allow, in number of hours.
* startConstraint (ZonedDateTime, optional): Earliest possible start time.
* endConstraint (ZonedDateTime, optional): Latest possible end time.