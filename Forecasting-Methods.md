## Summary Overview 
There are several different methods we can use for forecasting each with its own pros/cons. 

### New cases 
| Method  | Pros   | Cons |
|---|---|---|
|  New cases (raw) | <li> High granularity: In theory this would tell public officials exactly what days diagnosis will occur </li>  | <>   |   |   |
| New cases 7 day rolling average  | <li> Removes the noise associated with reporting delays in data. </li>  <li> Easier to see if model is learning disease trajectories </li>  | <li> Hard to forecast for non-stationary data and predict out of distribution events </li>   |   |   |
| New cases difference | <li> Still high granularity </li> <li> Works better on non-stationary data </li>  |   |   |   |
| 7 day rolling average difference  | <li> Removes the noise associated with reporting delays. </li>  <li> Helps solve non-stationary data problems </li>  | <li> Less intuitive and comparable to other models </li>   |   |   |
### Hospitalizations 

| Method  | Pros   | Cons |
|---|---|---|
|  New hospitalizations (raw) | <li> High granularity: In theory tell public officials exactly what days diagnosis will occur </li>  | <>   |   |   |
| Total active hospitalizations | <li> Removes the noise associated with reporting delays. </li>  <li> Easier to see if model is learning disease trajectories </li>  | <li> Hard to forecast for non-stationary data and predict out of distribution events </li>   |   |   |
| Hospitalizations difference| <li> Still high granularity </li> <li> Works better on non-stationary data </li>  |   |   |   |


### Analysis 