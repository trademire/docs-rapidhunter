# Temporal Metrics
Temporal metrics allow users to measure values of simple, platform, derived, and functional metrics in a moving time window, truly enabling users to design highly customized sophisticated indicators for decision making and analysis. An example of structure is given as follows:

```jsonc
"metricsTemporal": {
  "lastPrice10Mins": {                  // Arbitrarily name our temporal metric group as "lastPrice10Mins"
    "use": "marketSummary.lastPrice",   // Use "marketSummary.lastPrice" metric for all related measurements
    "binSecs": 60,                      // Each bin in moving window should have size of 60 seconds
    "counts": 10,                       // Number of bins should be 10 (therefore 60 * 10 = 600 seconds or 10 minute of moving window)
    "minimumBins": 1,                   // Minimum number of required bins for computations is 1, otherwise temporals returning NaN (not-a-number) value 
    "calculate": {                      // Calculations for "lastPrice10Mins" group is given in this structure
        "change": "change",                     // Arbitrarily name as "lastPrice10Mins.change",         which calculates change in whole window
        "mx": "high / 2.0",                     // Arbitrarily name this metric as "lastPrice10Mins.mx", which divides highest value of whole window by 2.
        "x1": "bin{1}.last + bin{2}.last",      // Arbitrarily name this metric as "lastPrice10Mins.x1", which sums up last prices of first and second oldest bins 
        "x2": "bins{1,10}.high",                // Arbitrarily name this metric as "lastPrice10Mins.x2", which finds highest value of bins in range of 1-10 (included)
        "x3": "bins{1,2,10}.close",             // Arbitrarily name this metric as "lastPrice10Mins.x3", which finds close value of bins in range of 1-10 (included) with step size of 2 
        "b2": "bins{open > close, 1}.avg",      // Arbitrarily name this metric as "lastPrice10Mins.b2", which finds bins where opening value is higher than close value, then take average of last price of these selected bins
        "b3": "bins{open > close, 10}.avg"      // Arbitrarily name this metric as "lastPrice10Mins.b3", which finds bins where opening value is higher than close value (provided that it can search most recent 10 bins), then take average of last price of these selected bins
    }
  },
  "changeEvolution": {                  // Arbitrarily name our temporal metric group as "changeEvolution"
    "use": "lastPrice10Mins.change",    // Use "lastPrice10Mins.change" for all related measurements, resulting in a second degree temporal, where bins are constructed from the evolution of "lastPrice10Mins.change"
    "binSecs": 60,                      // Each bin in moving window should have size of 60 seconds
    "counts": 10,                       // Number of bins should be 10 (therefore 60 * 10 = 600 seconds or 10 minute of moving window)
    "minimumBins": 1,                   // Minimum number of required bins for computations is 1, otherwise temporals returning NaN (not-a-number) value 
    "calculate": {                      // Calculations for "changeEvolution" group is given in this structure
      "high1": "high + marketSummary.askPrice", //  Arbitrarily name this metric as "changeEvolution.high1", which calculates the highest value in all bins, then add to "marketSummary.askPrice" 
      "low1": "bin{-1}.low + marketSummary.bidPrice", // Arbitrarily name this metric as "changeEvolution.low1",  which calculates the lowest value in newest bin (namely "bin{-1}.low"), then add to "marketSummary.bidPrice" 
      "hlAvg": "(changeEvolution.high1 + changeEvolution.low1) / 2", // Arbitrarily name this metric as "changeEvolution.hlAvg", which sums previously defined temporal bins "changeEvolution.high1" and "changeEvolution.low1", then divide by two.
      "sum1": "bins{changeEvolution.hlAvg > 0}.last_sum", // Arbitrarily name this metric as "changeEvolution.sum1", which selects bins where condition of "changeEvolution.hlAvg > 0" is satisfied and computes the sum of last values of all these selected bins.
    }
  }  
},
```

As mentioned in the example above, there are `10` bins with each of them having `60` seconds of duration, where  `"calculate"` then allows user to define various temporal metrics using this window. In general, users can use the following items in the definitions:
- Any built-in function or mathematical operation allowed in functional metrics (i.e., `log2`, `max`)
- Previously defined constant, simple, platform, derived, functional, and temporal metrics
- **Calculators**: Calculators over whole window (i.e., `high`, `last`, `open`) or partial selection of window bins followed by the calculation. Next sections give details of these calculators.
- **Selectors**: Selectors allow users to pick the whole window or a set if bins from this moving window according to filters. For instance, single bin  via `bin{...}` or multiple bins via `bins{...}` could be selected followed by `.` sign then the calculator, i.e., `bin{1}.open` selects the oldest bin and calculates its open value. If there is no selector used but just calculator then the calculation is performed over all bins in the whole window.
- Second degree temporals could be also defined, meaning that a previously defined temporal metric could be tracked/measured in another temporal (see `changeEvolution`), allowing users to track the changes of these temporals thanks to creation of windows with multiple bins. This can allow users to create even further complex indicators.

## Selectors
Single bin selector: `bin{BIN_NUMBER}` or `bin{-BIN_NUMBER}`
  - For example expression `bin{2}.open` selects the 2nd oldest bin and calculate its open value. In a similar fashion `bin{-2}.open` indicates the opening value of second newest bin. Suppose that we have a window of 10 bins, with the bin #number 1 being the oldest, and the bin 10 being the newest. The positive bin number notation (namely `BIN_NUMBER`) allows selection starting from the oldest, and negative bin number notation (namely `-BIN_NUMBER`) indicates selection from the newest. For instance, `bin{2}` means the second oldest bin (namely bin number 2), and `bin{-2}` means the second newest bin (namely bin number 9). 

Basic multiple bin selector: `bins{BIN_START}` or `bins{-BIN_START}`
  - For example expression `bins{4}.high` selects the bins between 4th oldest one and the newest one (total of 6 bins, for a window of 10 bins) and calculate the highest value among all measurements of the bins. In a similar manner, `bins{-4}.high` means picking the bins between 4th newest one and the newest bin (total of 4 bins, for a window of 10 bins) and extracting the highest value.

Interval-based multiple bin selector: `bins{BIN_START,BIN_END}` or `bins{-BIN_START,-BIN_END}`
  - For example expression `bins{5,10}.avg` selects bins in the interval of 5-10 (included), then calculates the average value of mean values of bins via `avg`. In a similar fashin, the negative notation described earlier for selection could be also used.

Interval and step-size based multiple bin selector: `bins{BIN_START,STEP_SIZE,BIN_END}` or `bins{-BIN_START,STEP_SIZE,-BIN_END}`
  - For example expression `bins{5,2,10}.avg` selects bins in the interval of 5-10 (included) with step size of 2 (therefore bins number 6, 8, and 10),  then calculates the average value of mean values of bins via `avg`. In a similar fashin, the negative notation described earlier for selection could be also used.

Filtered multiple bin selector: `bins{FILTER}`:
  - For example expression `bins{low < 3*high}.close` selects multiple bins on a condition that low value of a bin is 3 times lower than its close value, then determines the close value among these selected bins. Inside the filter term, the following local calculators could be used: `open`, `close`, `last`, `change`, `low`, `worst`, `high`, `best`, `span`, `span_avg`, `freq`, `avg`, `std`, `stderr`, `cv`, `wlen`, `wlenPos`, `wlenNeg`. Moreover, equations and simple/derived/functional metrics could be also used in the filter expression. Note that filter term should have a comparision/condition to be able to pick the bins. A detail of what kind of comparision oeprations could be used is given in the section of [**States and Start**](../080-states-and-start.md#operators-in-check-expressions), and omitted here for sake of avoiding repetition.

Filtered and range-based multiple bin filter : `bins{FILTER, BIN_COUNT}`: 
  - For example expression `bins{open > close, 5}.avg` selects multiple bins on a condition that open value of a bin is higher than its close value, but search is limited to last 5 recent bins. Then,  based on this selection, average value is calculated. 

Window selector: 
  - When there is no selector specified but purely a calculator (i.e., `change`), the selection is by default to be over the whole bins in moving window.

## Opening value (open) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `open` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **opening value** (first measurement in the first bin, otherwise closing value of previous bin is opening value of current bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`open`							      | `a`
|`open_avg`							  | `(a + b + c) / 3`  
|`open_sum`							  | `a  +  b  +  c`
|`open_absSum`						| `\|a\| + \|b\| + \|c\|`
|`open_powSum`						| `a^2 + b^2 + c^2`
|`open_diffSum`						| `(b - a)      +    (c - b)`
|`open_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`open_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`open_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`open_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`open_bestDist`					| absolute bin number of the best of `a`, `b`, and `c`
|`open_worst`						  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`open_worstDist`					|  absolute bin number of the worst of `a`, `b`, and `c`
|`open_high`						  | `max(a, b, c)`
|`open_highDist`					| absolute bin number of the highest of `a`, `b`, and `c`
|`open_low`							  | `min(a, b, c)`
|`open_lowDist`						| absolute bin number of the lowest of `a`, `b`, and `c`

## Closing value (close) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `close` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **closing value**  (last measured value in a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`close`							    | `c`
|`close_avg`						  | `(a + b + c) / 3`  
|`close_sum`						  | `a  +  b  +  c`
|`close_absSum`						| `\|a\| + \|b\| + \|c\|`
|`close_powSum`			      | `a^2 + b^2 + c^2`
|`close_diffSum`			    | `(b - a)      +    (c - b)`
|`close_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`close_diffAbsPowSum`		| `\|b - a\|^2    +    \|c - b\|^2`
|`close_absDiffPowSum`		|	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`close_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`close_bestDist`					| absolute bin number of the best of `a`, `b`, and `c`
|`close_worst`					  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`close_worstDist`			  |  absolute bin number of the worst of `a`, `b`, and `c`
|`close_high`						  | `max(a, b, c)`
|`close_highDist`					| absolute bin number of the highest of `a`, `b`, and `c`
|`close_low`						  | `min(a, b, c)`
|`close_lowDist`				  | absolute bin number of the lowest of `a`, `b`, and `c`

## Last value (last) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `last` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **last value** (last measured value in a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`last`							      | `c`
|`last_avg`							  | `(a + b + c) / 3`  
|`last_sum`							  | `a  +  b  +  c`
|`last_absSum`						| `\|a\| + \|b\| + \|c\|`
|`last_powSum`						| `a^2 + b^2 + c^2`
|`last_diffSum`						| `(b - a)      +    (c - b)`
|`last_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`last_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`last_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`last_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`last_bestDist`					| absolute bin number of the best of `a`, `b`, and `c`
|`last_worst`						  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`last_worstDist`					|  absolute bin number of the worst of `a`, `b`, and `c`
|`last_high`						  | `max(a, b, c)`
|`last_highDist`					| absolute bin number of the highest of `a`, `b`, and `c`
|`last_low`							  | `min(a, b, c)`
|`last_lowDist`						| absolute bin number of the lowest of `a`, `b`, and `c`

## Percentage change  (change) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `change` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **percentage change** (percentage change of close value compared to opening value)  are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`change`							    | `100 * (c3/o1) - 100`
|`change_avg`						  | `(a + b + c) / 3`  
|`change_sum`						  | `a  +  b  +  c`
|`change_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`change_powSum`				  | `a^2 + b^2 + c^2`
|`change_diffSum`				  | `(b - a)      +    (c - b)`
|`change_diffAbsSum`		  | `\|b - a\|      +    \|c - b\|`
|`change_diffAbsPowSum`   | `\|b - a\|^2    +    \|c - b\|^2`
|`change_absDiffPowSum`   |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`change_best`					  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`change_bestDist`			  | absolute bin number of the best of `a`, `b`, and `c`
|`change_worst`					  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`change_worstDist`			  |  absolute bin number of the worst of `a`, `b`, and `c`
|`change_high`					  | `max(a, b, c)`
|`change_highDist`			  | absolute bin number of the highest of `a`, `b`, and `c`
|`change_low`						  | `min(a, b, c)`
|`change_lowDist`				  | absolute bin number of the lowest of `a`, `b`, and `c`

## Lowest value (low) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `low` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **low value** (lowest measurement among single/multiple measurements in a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`low`							      | `min(a, b, c)`
|`lowDist`							  | absolute bin number of the lowest of `a`, `b`, and `c`
|`low_avg`							  | `(a + b + c) / 3`  
|`low_sum`							  | `a  +  b  +  c`
|`low_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`low_powSum`						  | `a^2 + b^2 + c^2`
|`low_diffSum`						| `(b - a)      +    (c - b)`
|`low_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`low_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`low_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`low_best`						    |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`low_bestDist`					  | absolute bin number of the best of `a`, `b`, and `c`
|`low_worst`						  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`low_worstDist`					|  absolute bin number of the worst of `a`, `b`, and `c`
|`low_high`						    | `max(a, b, c)`
|`low_highDist`					  | absolute bin number of the highest of `a`, `b`, and `c`
|`low_low`							  | `min(a, b, c)`
|`low_lowDist`						| absolute bin number of the lowest of `a`, `b`, and `c`

## Worst value (worst) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `worst` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **worst value** (worst value measurement among single/multiple measurements in a given bin, where worst being lowest value in buy side or highest in sell side) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`worst`							      | `min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`worstDist`							  | absolute bin number of the worst of `a`, `b`, and `c`
|`worst_avg`							  | `(a + b + c) / 3`  
|`worst_sum`							  | `a  +  b  +  c`
|`worst_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`worst_powSum`						  | `a^2 + b^2 + c^2`
|`worst_diffSum`						| `(b - a)      +    (c - b)`
|`worst_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`worst_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`worst_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`worst_best`						    |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`worst_bestDist`					  | absolute bin number of the best of `a`, `b`, and `c`
|`worst_worst`						  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`worst_worstDist`					|  absolute bin number of the worst of `a`, `b`, and `c`
|`worst_high`						    | `max(a, b, c)`
|`worst_highDist`					  | absolute bin number of the highest of `a`, `b`, and `c`
|`worst_low`							  | `min(a, b, c)`
|`worst_lowDist`						| absolute bin number of the lowest of `a`, `b`, and `c`

## Highest value (high) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `high` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **high value** (highest measurement among single/multiple measurements in a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`high`							      | `max(a, b, c)`
|`highDist`							  | absolute bin number of the highest of `a`, `b`, and `c`
|`high_avg`							  | `(a + b + c) / 3`  
|`high_sum`							  | `a  +  b  +  c`
|`high_absSum`				    | `\|a\| + \|b\| + \|c\|`
|`high_powSum`						| `a^2 + b^2 + c^2`
|`high_diffSum`						| `(b - a)      +    (c - b)`
|`high_diffAbsSum`			  | `\|b - a\|      +    \|c - b\|`
|`high_diffAbsPowSum`	    | `\|b - a\|^2    +    \|c - b\|^2`
|`high_absDiffPowSum`	    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`high_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`high_bestDist`				  | absolute bin number of the best of `a`, `b`, and `c`
|`high_worst`						  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`high_worstDist`					|  absolute bin number of the worst of `a`, `b`, and `c`
|`high_high`						  | `max(a, b, c)`
|`high_highDist`				  | absolute bin number of the highest of `a`, `b`, and `c`
|`high_low`							  | `min(a, b, c)`
|`high_lowDist`						| absolute bin number of the lowest of `a`, `b`, and `c`

## Best value (best) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `best` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **best value** (best value measurement among single/multiple measurements in a given bin, where best being highest value in buy side or lowest in sell side) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`best`							      | `max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`bestDist`							  | absolute bin number of the best of `a`, `b`, and `c`
|`best_avg`							  | `(a + b + c) / 3`  
|`best_sum`							  | `a  +  b  +  c`
|`best_absSum`					  | `\|a\| + \|b\| + \|c\|`
|`best_powSum`						| `a^2 + b^2 + c^2`
|`best_diffSum`						| `(b - a)      +    (c - b)`
|`best_diffAbsSum`			  | `\|b - a\|      +    \|c - b\|`
|`best_diffAbsPowSum`	    | `\|b - a\|^2    +    \|c - b\|^2`
|`best_absDiffPowSum`	    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`best_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`best_bestDist`				  | absolute bin number of the best of `a`, `b`, and `c`
|`best_worst`						  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`best_worstDist`					|  absolute bin number of the worst of `a`, `b`, and `c`
|`best_high`						  | `max(a, b, c)`
|`best_highDist`				  | absolute bin number of the highest of `a`, `b`, and `c`
|`best_low`							  | `min(a, b, c)`
|`best_lowDist`						| absolute bin number of the lowest of `a`, `b`, and `c`

## Span percentage (span) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `span` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **span percentage** (percentage difference of highest value compared to lowest value in measurements in a given bin) are represented as `a`, `b` and `c` accordingly. Assume also that highest value of each of these bins are denoted as `h1`, `h2`, `h3` and lowest values as `l1`, `l2`, and `l3`.  Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`span`							      | `100 * (max(h1, h2, h3) - min(l1, l2, l3)) / min(l1, l2, l3)).`
|`span_avg`						    | `(a + b + c) / 3`  
|`span_sum`						    | `a  +  b  +  c`
|`span_absSum`						| `\|a\| + \|b\| + \|c\|`
|`span_powSum`			      | `a^2 + b^2 + c^2`
|`span_diffSum`			      | `(b - a)      +    (c - b)`
|`span_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`span_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`span_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`span_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`span_bestDist`					| absolute bin number of the best of `a`, `b`, and `c`
|`span_worst`					    |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`span_worstDist`			    |  absolute bin number of the worst of `a`, `b`, and `c`
|`span_high`						  | `max(a, b, c)`
|`span_highDist`					| absolute bin number of the highest of `a`, `b`, and `c`
|`span_low`						    | `min(a, b, c)`
|`span_lowDist`				    | absolute bin number of the lowest of `a`, `b`, and `c`

## Frequency value (freq) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `freq` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **frequency value** (number of sign/side changes compared to moving average value within given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`freq`							      | `a + b + c`
|`freq_avg`						    | `(a + b + c) / 3`  
|`freq_sum`						    | `a  +  b  +  c`
|`freq_absSum`						| `\|a\| + \|b\| + \|c\|`
|`freq_powSum`			      | `a^2 + b^2 + c^2`
|`freq_diffSum`			      | `(b - a)      +    (c - b)`
|`freq_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`freq_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`freq_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`freq_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`freq_bestDist`					| absolute bin number of the best of `a`, `b`, and `c`
|`freq_worst`					    |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`freq_worstDist`			    |  absolute bin number of the worst of `a`, `b`, and `c`
|`freq_high`						  | `max(a, b, c)`
|`freq_highDist`					| absolute bin number of the highest of `a`, `b`, and `c`
|`freq_low`						    | `min(a, b, c)`
|`freq_lowDist`				    | absolute bin number of the lowest of `a`, `b`, and `c`

## Average value (avg) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `avg` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **average value** (average value of single/multiple measurements in a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`avg`							      | `(a + b + c) / 3`
|`avg_avg`						    | `(a + b + c) / 3`  
|`avg_sum`						    | `a  +  b  +  c`
|`avg_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`avg_powSum`			        | `a^2 + b^2 + c^2`
|`avg_diffSum`			      | `(b - a)      +    (c - b)`
|`avg_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`avg_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`avg_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`avg_best`						    |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`avg_bestDist`					  | absolute bin number of the best of `a`, `b`, and `c`
|`avg_worst`					    |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`avg_worstDist`			    |  absolute bin number of the worst of `a`, `b`, and `c`
|`avg_high`						    | `max(a, b, c)`
|`avg_highDist`					  | absolute bin number of the highest of `a`, `b`, and `c`
|`avg_low`						    | `min(a, b, c)`
|`avg_lowDist`				    | absolute bin number of the lowest of `a`, `b`, and `c`

## Standard deviation (std) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `std` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **standard deviation** (standard deviation of single/multiple measurements in a given bin) are represented as `a`, `b` and `c` accordingly. Assume also that the average values of these bins are denoted as `o1`, `o2`, `o3` accordingly and the square root function is represented by `sqrt(...)`. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`std`							      | result is `sqrt(x - y^2)` where `x = (o1^2 + o2^2 + o3^2) / 3` and `y = (o1 + o2 + o3)/3`
|`std_avg`						    | `(a + b + c) / 3`  
|`std_sum`						    | `a  +  b  +  c`
|`std_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`std_powSum`			        | `a^2 + b^2 + c^2`
|`std_diffSum`			      | `(b - a)      +    (c - b)`
|`std_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`std_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`std_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`std_best`						    |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`std_bestDist`					  | absolute bin number of the best of `a`, `b`, and `c`
|`std_worst`					    |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`std_worstDist`			    |  absolute bin number of the worst of `a`, `b`, and `c`
|`std_high`						    | `max(a, b, c)`
|`std_highDist`					  | absolute bin number of the highest of `a`, `b`, and `c`
|`std_low`						    | `min(a, b, c)`
|`std_lowDist`				    | absolute bin number of the lowest of `a`, `b`, and `c`
 
 ### Standard error (stderr) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `stderr` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **standard error** (standard error of single/multiple measurements in a given bin) are represented as `a`, `b` and `c` accordingly. Assume also that the average values of these bins are denoted as `o1`, `o2`, `o3` accordingly, the mean of these averages as `x`, their standard deviation as `y`, and the square root function as `sqrt(...)`. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`stderr`							    | `y / sqrt(3)`
|`stderr_avg`						  | `(a + b + c) / 3`  
|`stderr_sum`						  | `a  +  b  +  c`
|`stderr_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`stderr_powSum`			    | `a^2 + b^2 + c^2`
|`stderr_diffSum`			    | `(b - a)      +    (c - b)`
|`stderr_diffAbsSum`		  | `\|b - a\|      +    \|c - b\|`
|`stderr_diffAbsPowSum`   | `\|b - a\|^2    +    \|c - b\|^2`
|`stderr_absDiffPowSum`   |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`stderr_best`					  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`stderr_bestDist`			  | absolute bin number of the best of `a`, `b`, and `c`
|`stderr_worst`					  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`stderr_worstDist`			  |  absolute bin number of the worst of `a`, `b`, and `c`
|`stderr_high`					  | `max(a, b, c)`
|`stderr_highDist`			  | absolute bin number of the highest of `a`, `b`, and `c`
|`stderr_low`						  | `min(a, b, c)`
|`stderr_lowDist`				  | absolute bin number of the lowest of `a`, `b`, and `c`

## Variation coefficient (cv) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `cv` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **variation coefficient** (variation coefficient of single/multiple measurements in a given bin) are represented as `a`, `b` and `c` accordingly.  Assume also the average value of mean values of bins as `x`, its standard deviation as `y`.  Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`cv`							        | `y / x`
|`cv_avg`						      | `(a + b + c) / 3`  
|`cv_sum`						      | `a  +  b  +  c`
|`cv_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`cv_powSum`			        | `a^2 + b^2 + c^2`
|`cv_diffSum`			        | `(b - a)      +    (c - b)`
|`cv_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`cv_diffAbsPowSum`		    | `\|b - a\|^2    +    \|c - b\|^2`
|`cv_absDiffPowSum`		    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`cv_best`						    |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`cv_bestDist`					  | absolute bin number of the best of `a`, `b`, and `c`
|`cv_worst`					      |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`cv_worstDist`			      |  absolute bin number of the worst of `a`, `b`, and `c`
|`cv_high`						    | `max(a, b, c)`
|`cv_highDist`					  | absolute bin number of the highest of `a`, `b`, and `c`
|`cv_low`						      | `min(a, b, c)`
|`cv_lowDist`				      | absolute bin number of the lowest of `a`, `b`, and `c`

## Percentage change length (wlen) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `wlen` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **percentage change length** (percentage change of last measurement compared to previous measurement, accumulated over all measurements within a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`wlen`							      | `a + b + c`
|`wlen_avg`						    | `(a + b + c) / 3`  
|`wlen_sum`						    | `a  +  b  +  c`
|`wlen_absSum`				    | `\|a\| + \|b\| + \|c\|`
|`wlen_powSum`			      | `a^2 + b^2 + c^2`
|`wlen_diffSum`			      | `(b - a)      +    (c - b)`
|`wlen_diffAbsSum`			  | `\|b - a\|      +    \|c - b\|`
|`wlen_diffAbsPowSum`	    | `\|b - a\|^2    +    \|c - b\|^2`
|`wlen_absDiffPowSum`	    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`wlen_best`						  |	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`wlen_bestDist`				  | absolute bin number of the best of `a`, `b`, and `c`
|`wlen_worst`					    |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`wlen_worstDist`			    |  absolute bin number of the worst of `a`, `b`, and `c`
|`wlen_high`						  | `max(a, b, c)`
|`wlen_highDist`				  | absolute bin number of the highest of `a`, `b`, and `c`
|`wlen_low`						    | `min(a, b, c)`
|`wlen_lowDist`				    | absolute bin number of the lowest of `a`, `b`, and `c`

## Percentage change length in positive direction (wlenPos) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `wlenPos` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **percentage change length in positive direction** (percentage change of last measurement compared to previous measurement, only if positive movement, accumulated over all such measurements within a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`wlenPos`							  | `a + b + c`
|`wlenPos_avg`					  | `(a + b + c) / 3`  
|`wlenPos_sum`					  | `a  +  b  +  c`
|`wlenPos_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`wlenPos_powSum`			    | `a^2 + b^2 + c^2`
|`wlenPos_diffSum`			  | `(b - a)      +    (c - b)`
|`wlenPos_diffAbsSum`			| `\|b - a\|      +    \|c - b\|`
|`wlenPos_diffAbsPowSum`	| `\|b - a\|^2    +    \|c - b\|^2`
|`wlenPos_absDiffPowSum`	|	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`wlenPos_best`						|	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`wlenPos_bestDist`				| absolute bin number of the best of `a`, `b`, and `c`
|`wlenPos_worst`				  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`wlenPos_worstDist`		  |  absolute bin number of the worst of `a`, `b`, and `c`
|`wlenPos_high`					  | `max(a, b, c)`
|`wlenPos_highDist`			  | absolute bin number of the highest of `a`, `b`, and `c`
|`wlenPos_low`					  | `min(a, b, c)`
|`wlenPos_lowDist`			  | absolute bin number of the lowest of `a`, `b`, and `c`

## Percentage change length in negative direction (wlenNeg) computation and its variants
Given all bins in a moving window or partial selection of bins, the computation such as `wlenNeg` and its variants could be performed on these bins to design sophisticated temporal metrics. For instance, assume that we have selected three bins with each of their **percentage change length in negative direction** (percentage change of last measurement compared to previous measurement, only if negative movement, accumulated over all such measurements within a given bin) are represented as `a`, `b` and `c` accordingly. Our computations and their related examples are then given as follows:

| Calculator name         |  Example
|-------------------------|-----------------------------------------------
|`wlenNeg`							  | `a + b + c`
|`wlenNeg_avg`					  | `(a + b + c) / 3`  
|`wlenNeg_sum`					  | `a  +  b  +  c`
|`wlenNeg_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`wlenNeg_powSum`			    | `a^2 + b^2 + c^2`
|`wlenNeg_diffSum`			  | `(b - a)      +    (c - b)`
|`wlenNeg_diffAbsSum`			| `\|b - a\|      +    \|c - b\|`
|`wlenNeg_diffAbsPowSum`	| `\|b - a\|^2    +    \|c - b\|^2`
|`wlenNeg_absDiffPowSum`	|	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`wlenNeg_best`						|	`max(a, b, c)` when in buy side, or `min(a, b, c)` when in sell side
|`wlenNeg_bestDist`				| absolute bin number of the best of `a`, `b`, and `c`
|`wlenNeg_worst`				  |	`min(a, b, c)` when in buy side, or `max(a, b, c)` when in sell side
|`wlenNeg_worstDist`		  |  absolute bin number of the worst of `a`, `b`, and `c`
|`wlenNeg_high`					  | `max(a, b, c)`
|`wlenNeg_highDist`			  | absolute bin number of the highest of `a`, `b`, and `c`
|`wlenNeg_low`					  | `min(a, b, c)`
|`wlenNeg_lowDist`			  | absolute bin number of the lowest of `a`, `b`, and `c`

## Total number of bins (nrOfBins) computation
Given all bins in a moving window or partial selection of bins, the computation `nrOfBins` returns the number of bins that were selected.

## Total number of measurement samples (nrOfSamples) computation
Given all bins in a moving window or partial selection of bins, the computation `nrOfSamples` returns the total number of measurement samples taken.

