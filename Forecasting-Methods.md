## Summary Overview 
There are several different methods we can use for forecasting each with its own pros/cons. 

### New cases 

Providing the number of new cases expected for a given time period is important with respect to monitoring pandemic growth and tracking the pandemic. 

| Method  | Pros   | Cons |
|---|---|---|
|  New cases (raw) | <li> High granularity: In theory this would tell public officials exactly what days diagnosis will occur </li>  | <>   |   |   |
| New cases 7 day rolling average  | <li> Removes the noise associated with reporting delays in data. </li>  <li> Easier to see if model is learning disease trajectories </li>  | <li> Hard to forecast for non-stationary data and predict out of distribution events </li>   |   |   |
| New cases difference | <li> Still high granularity </li> <li> Works better on non-stationary data </li>  |   |   |   |
| 7 day rolling average difference  | <li> Removes the noise associated with reporting delays. </li>  <li> Helps solve non-stationary data problems </li>  | <li> Less intuitive and comparable to other models </li>  <li> Errors will compound </li>  |   |   |

### Hospitalizations 

Forecasting the number of hospitalization helps with planning hospital staffing resources and monitoring how dire the situation. This is probably of greater utility to hospital officials than raw case numbers.

| Method  | Pros   | Cons |
|---|---|---|
|  New hospitalizations (raw) | <li> High granularity: In theory tell public officials exactly what days diagnosis will occur </li>  | <>   |   |   |
| Total active hospitalizations | <li> Removes the noise associated with reporting delays. </li>  <li> Easier to see if model is learning disease trajectories </li>  | <li> Hard to forecast for non-stationary data and predict out of distribution events </li>   |   |   |
| Hospitalizations difference| <li> Still high granularity </li> <li> Works better on non-stationary data </li>  |   |   |   |
| Active ICU admission| <li> Still high granularity </li> <li> Works better on non-stationary data </li>  |   |   |   |


### ICU Beds


### Analysis 