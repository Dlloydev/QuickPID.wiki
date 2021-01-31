## AutoTune RC Filter

The `AutoTune` command will take about 8 seconds to complete.

### Circuit

Use any resistor from 10K to 100K.

<center>![img](https://user-images.githubusercontent.com/63488701/106304299-30646880-6229-11eb-8ea8-df1c41bd2326.png)</center>

### Settings

`int autoTunePrint = 1; // on(1), off(0)`

Turn on serial print output when using Serial Monitor to view AutoTune status and results. Turn off AutoTune print output when using Serial Plotter to prevent the plot labels from being overwritten.

### Serial Printer

![image](https://user-images.githubusercontent.com/63488701/106348235-b5d03300-6292-11eb-84e3-1daa5544f75a.png)

Note that the measured and calculated `Tu` value (0.41) is a pretty good estimation of the [RC time constant](http://www.referencedesigner.com/rfcal/cal_05.php) (0.47 sec).

### Serial Plotter

In this plot, POn was set to 0.5 and it shows 2 step response tests. Note that just after opening the plotter window, it will remain empty for about 12 seconds while the AutoTune function runs.  

![image](https://user-images.githubusercontent.com/63488701/106348339-8ec63100-6293-11eb-83fb-beb9368d0496.png)

### POn

| POn  | Response                                                     |
| ---- | ------------------------------------------------------------ |
| 1.0  | 100% Proportional on Error. The AutoTune normally creates about 25% overshoot with ¼ wave decay response . |
| 0.5  | 50% Proportional on Error, 50% Proportional on Measurement. The AutoTune normally creates some overshoot. |
| 0.0  | 100% Proportional on Measurement. The AutoTune will normally not create any overshoot. |

<center>![POn](https://user-images.githubusercontent.com/63488701/104958919-fe3c4680-599e-11eb-851e-73f26291d3e5.gif)</center>

