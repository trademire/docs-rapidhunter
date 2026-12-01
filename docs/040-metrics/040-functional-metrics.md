# Functional Metrics
Functional metrics allow users to define sophisticated equations given built-in functions and metrics defined earlier (namely constant, simple, platform, derived). An example structure is given as follows:

```jsonc
  "metricsFunctional": { 
    "potentialGainPercentage": "100.0 * (depthSideCurrentAvgPrice5/tradesSideCross.last_price) - 100.0",  // Arbitrarily name a functional metric as "potentialGainPercentage" and use previously defined metrics in the equation 
    "orderLossValue": "100.0 * (marketSummary.bestPriceSideCurrent /tradesSideCross.last_price) - 100.0", // ...
    "orderLossTarget": "5.0 + (10.0 - 0.1*max(tradesSideCross.last_durationHours, hourMax))",             // ...
    "rushWildLimit": "0.4 * tradesSideCross.last_durationHours"                                           // ...
  },
```

As mentioned earlier, metrics defined earlier and mathematical operations/functions can be implemented by the user. A set of built-in functions that are supported as follows:

| Name	    | Argument Count | Description
|-----------|----------------|--------------------------------
|`sin`			  | 1			      | sine function
|`cos`			  | 1			      | cosine function
|`tan`			  | 1			      | tangens function
|`asin`			  | 1			      | arcus sine function
|`acos`			  | 1			      | arcus cosine function
|`atan`			  | 1			      | arcus tangens function
|`sinh`			  | 1			      | hyperbolic sine function
|`cosh`			  | 1			      | hyperbolic cosine
|`tanh`			  | 1			      | hyperbolic tangens function
|`asinh`			| 1			      | hyperbolic arcus sine function
|`acosh`			| 1			      | hyperbolic arcus tangens function
|`atanh`			| 1			      | hyperbolic arcur tangens function
|`log2`			  | 1			      | logarithm to the base `2`
|`log10`			| 1			      | logarithm to the base `10`
|`log`			  | 1			      | logarithm to base `e (2.71828...)`
|`ln`				  | 1			      | logarithm to base `e (2.71828...)`
|`exp`			  | 1			      | `e` raised to the power of `x`
|`sqrt`			  | 1			      | square root of a value
|`sign`			  | 1			      | sign function `-1` if `x<0`; `1` if `x>0`
|`rint`			  | 1			      | round to nearest integer
|`abs`			  | 1			      | absolute value
|`min`			  | variable		| min of all arguments
|`max`			  | variable		| max of all arguments
|`sum`			  | variable		| sum of all arguments
|`avg`			  | variable		| mean value of all arguments

