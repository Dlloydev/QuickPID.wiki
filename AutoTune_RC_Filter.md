## AutoTune RC Filter

The `AutoTune` command will take not much more than the time it takes to run a 1-cycle relay test, which is not much more than the ultimate period or [RC time constant](http://www.referencedesigner.com/rfcal/cal_05.php) .

This circuit has been tested using:

1.  `R = 1K and C = 94µF where t = 94ms`
2. `R = 10K and C = 94µF where t = 0.94s`
3. `R = 200K and C = 94µF where t = 18.8s`

### Circuit Example

![img](https://user-images.githubusercontent.com/63488701/106304299-30646880-6229-11eb-8ea8-df1c41bd2326.png)

### Settings

`int autoTunePrint = 1; // on(1), off(0)`

Turn on serial print output when using Serial Monitor to view AutoTune status and results. Turn off AutoTune print output when using Serial Plotter to prevent the plot labels from being overwritten.

`int tuningRule = 2;`

There are 9 possible tuning rules available. See the description at the top of the sketch.

`float POn = 1.0;`

This controls the mix of proportional on error to proportional on measurement used in calculations (0.0-1.0) The default 1.0 represents 100% P on E, 0% P on M.

### Serial Plotter

In this plot, the RC filter was `R = 1K and C = 94µF where t = 94ms.  

### ![image](https://user-images.githubusercontent.com/63488701/107688876-235a6700-6c76-11eb-8960-389cdb21b233.png)

### Serial Printer

![image](https://user-images.githubusercontent.com/63488701/108006079-74e15980-6fc8-11eb-908b-01a536a064cd.png)

