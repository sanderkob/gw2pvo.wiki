The original gw2pvo program was designed to fetch data from the sems portal website and upload it to PVoutput.
It could not handle energy use, as can be measured with a smart meter.
There are several options to combine smart meter energy data with solar generation data for PVoutput graphs.
Principally, the energy use can be deducted from the generated (solar) energy and the import/export energy of the total installation.

### Nomenclature
The following terms will be used (with in brackets the PVoutput api codes):
* Generated Energy (v1)
* Generated Power (v2)
* Consumed Energy (v3)
* Consumed Power (v4)
* Import Energy
* Import Power (v4)
* Export Energy
* Export Power (v2)

### Formulas
All values of power and energy are positive integer values.
At any moment the following relations are valid:


     Consumed Energy = Generated Energy + Import Energy - Export Energy


     Consumed Power= Generated Power + Import Power - Export Power

Power and energy can be mutually transformed by calculation, because the accumulation of power over time is equivalent to an amount of energy:


      power [W] = energy [Wh] / time period [h]

and likewise:

     energy [Wh] = power [W] * time period [h]

All the above calculation can be done before uploading data to PVoutput.

But by using the addstatus command from the PVoutput api ( [https://pvoutput.org/help/api_specification.html#add-status-service](https://pvoutput.org/help/api_specification.html#add-status-service) ) the calculation can also be done by PVoutput.

### PVoutput functionalities

Firstly, when uploading only energy data, PVoutput automatically calculates the power data. The time period (so the equations above) is the time between the uploads (5, 10 or 15 minutes). <br><br>
Secondly, when uploading energy data you can send cumulative values ('lifetime energy values'). This makes it easy to upload meter readings without the need to calculate the energy increase since midnight. <br>For PVoutput to treat the energy data als cumulative (meter) data, a c1 flag (cumulative flag) has to be uploaded with the data:

     c1 = 1 - Both v1 and v3 values are lifetime energy values.

     c1 = 2 - Only v1 generation is a lifetime energy value.

     c1 = 3 - Only v3 consumption is a lifetime energy value.<br><br>
Lastly, PVoutput can calculate the consumed power from the generated power when the total import/export power is uploaded.<br>
In practice this is achieved by first uploading generated power and/or generated energy, followed by an upload  of import and export power, with the same date and time and n=1 (net flag).


### Problems
This all sounds simple and easy.<br>
However, problems arise because of limited resolution (number of digits) and inequal sample intervals.
The energy output from the sems portal api has a resolution of 0.1 kWh and generates a ripple in the PVoutput energy graph.
This is only noticeable at low energy values, typically below 3kWh.
At high solar powers, the consumed power is the difference of two large numbers and occasionally can become negative.
This can become worse if the sample intervals are not aligned.
In a program the consumed power can be prevented from becoming negative.
It is conceivable that by proper averaging of data over the sample interval (typically 5 minutes) the occurence of negative calculated energy can be prevented.

### Criteria for good solutions
The following criteria can be envisioned for a program to incorporate upload from sems portal and a smart meter:
1. consumed power does not become negative and preferably does not become lower than the average consumed power
2. generated and consumed energyshow smooth curves
3. day totals for generated and consumed energy are equal to the totals as reported by sems portal and the smart meter
1. occasionally missed smes portal data should not invalidate the data
4. data should be valid when the program is (re)started irrespective of the time of day


