The following solutions were tested:
1. Upload of v1, v2, v3, v4, n=0
this is the standard solutions where all calculations are done before uploading data to PVoutput
1. Upload of v2, followed by v2/v4 (import/export) and n=1
1. Averaging of smes portal data and smart meter data
1. Averaging of only smart meter data
## Upload of v1, v2, v3, v4, n=0
This approach has been in operaton for more than two years and 
## Upload of v2, followed by v2/v4 (import/export) and n=1
Since in this solutions the generated energy data are not restricted to one decimal, the energy curves are smooth

## Averaging of both sems portal data and smart meter data
Averaging of sems portal data seems a good solution. However, by not using the sems portal data eday_kWh, no running total is avilable.<br>
Instead, the running total of generated eenrgy has to be calculated. THis method fails of the program is started during the period that solar energy is generated.
Averaging of the smart meter data on the other hand seems a logical choice. Consumer power can show large fluctuations so some kind of smoothing seems apprtopriate.
Many smart meters and their interfaces may provide smooting to a certain degree.<br>
The Beeclear interface for DSRM meters with a P1 port does not provide for smoothinh.
Therefore the following scheme was developed.
### Beeclear smooting
Via the Beeclear api, the actual smart meter readings can be downloaded. The data are typically 35 to 40 seconds old, but have an epoch timestamp.
With the smart meter interface (sm_api) data are downloaded and the meter readings stored together with the timestamp.<br>
At the next sample time (typically after 5 minutes) new meter readings are downloaded and compared to the earlier (stored) readings. The difference is the averaged energy imported or exported during one sample interval. The values can be corrected for the actual interval length by calculating the time between the two timestamps. It should be noted that because of this approach there can be both import and export of energy during one sample period.
The following solutions does not suffer from, this since in still relies on the eday_kwh data that are always avaiable.
## Averaging of only smart meter data