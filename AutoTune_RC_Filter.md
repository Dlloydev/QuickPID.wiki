## AutoTune RC Filter

The `AutoTune` command will take not much more than the time it takes to run a 2-cycle relay test, which is not much more than 2 times the ultimate period or [RC time constant](http://www.referencedesigner.com/rfcal/cal_05.php) .

This circuit has been tested using:

1.  `R = 1K and C = 94µF where t = 94ms`
2. `R = 10K and C = 94µF where t = 0.94s`
3. `R = 200K and C = 94µF where t = 18.8s`

To ensure that the PID sample time is about 10x faster than lowest RC time constant under test, the `SetSampleTumeUs(5000)` command was run to set the PID for 5ms updates. Since the AutoTune will determine the ultimate period `Tu`, it's possible to automatically set the sample time µs based on this by using `Tu * 1000000`.

### Circuit Example

![img](https://user-images.githubusercontent.com/63488701/106304299-30646880-6229-11eb-8ea8-df1c41bd2326.png)

### Settings

`int autoTunePrint = 1; // on(1), off(0)`

Turn on serial print output when using Serial Monitor to view AutoTune status and results. Turn off AutoTune print output when using Serial Plotter to prevent the plot labels from being overwritten.

`int tuningRule = 2;`

There are 8 possible tuning rules available. See the description at the top of the sketch.

`float POn = 1.0;`

This controls the mix of proportional on error to proportional on measurement used in calculations (0.0-1.0) The default 1.0 represents 100% P on E, 0% P on M.

### Serial Plotter

In this plot, the RC filter was `R = 1K and C = 94µF where t = 94ms` and `sampleTimeUs` set to 10000 (10ms).  

### ![image](https://user-images.githubusercontent.com/63488701/107688876-235a6700-6c76-11eb-8960-389cdb21b233.png)

### Serial Printer

![image](https://user-images.githubusercontent.com/63488701/107686554-61a25700-6c73-11eb-90ca-8d32818fd0ac.png)

