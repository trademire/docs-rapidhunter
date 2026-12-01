# Constant Metrics
Constant metrics allow users to define a set of parameters which can be later used in other parts of profile, to avoid going over hard-coded values written in multiple places, thus reducing the errors and increasing the readability of the profile.

```jsonc
"metricsConstant": {
  "hourMax": 100,                     // Arbitrarily define a metric called "hourMax" and set its value to 100.0
  "date1": "2022-09-27T18:00:00.000Z" // Specify a date in ISO 8601 format (https://www.iso.org/iso-8601-date-and-time-format.html). This date is automatically converted to Unix timestamp in seconds, in order to be able to use it in metrics manipulations (see https://www.epochconverter.com for an example of conversion)
}, 
```
