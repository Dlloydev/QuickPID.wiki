## AutoTune RC Filter

The `AutoTune` command will take not much more than the time it takes to run a 1-cycle relay test, which is not much more than the ultimate period or [RC time constant](http://www.referencedesigner.com/rfcal/cal_05.php) .

<div><img align="right" src="https://user-images.githubusercontent.com/63488701/108603431-d6614980-7375-11eb-9f64-603c91cca476.png" /></div>This circuit has been tested using:

- R = 1K and C = 100µF where t = 0.1s
- R = 10K and C = 100µF where t = 1s
- R = 200K and C = 100µF where t = 20s



### Settings

- `int autoTunePrint = 1; // on(1), off(0)`
- Turn on serial print output when using Serial Monitor to view AutoTune status and results. Turn off AutoTune print output when using Serial Plotter to prevent the plot labels from being overwritten.

- There are 10 possible tuning rules available. See sketch for details.

- `POn` controls the mix of Proportional on Error to Proportional on Measurement. Range is 0.0-1.0, default = 1.0 
- `DOn` controls the mix of Derivative on Error to Derivative on Measurement. Range is 0.0-1.0, default = 0.0

### Simulating a Reverse Acting Controller

To simulate a reverse acting controller, first the controller is initialized like this:

```c++
QuickPID myQuickPID(&Input, &Output, &Setpoint, Kp, Ki, Kd, POn, DOn, QuickPID::REVERSE);
```

Then, the Input value is base on a flipped reading, like this:

```c++
Input = (InputMax - myQuickPID.analogReadFast(inputPin)); // simulate reverse acting controller 
```

See examples [AutoTune_Filter_DIRECT.ino](https://github.com/Dlloydev/QuickPID/blob/master/examples/AutoTune_Filter_DIRECT/AutoTune_Filter_DIRECT.ino) and [AutoTune_Filter_REVERSE.ino](https://github.com/Dlloydev/QuickPID/blob/master/examples/AutoTune_Filter_REVERSE/AutoTune_Filter_REVERSE.ino).

### Serial Plots

For these plots, the `ZIEGLER_NICHOLS_PID` tuning rule was used which has some overshoot. Also, POn = 1.0 was used which is 100% proportional on error. If necessary, the overshoot can easily be reduced by using a lower POn setting, for example, 0.5, which will be 50% proportional on error, 50% proportional on measurement. Also, there are other tuning rules available or new tuning parameters can be entered manually.

**`tuningRule = 1 (ZIEGLER_NICHOLS_PID)`**

| AutoTune_Filter_DIRECT.ino    POn = 1.0                      | AutoTune_Filter_DIRECT.ino    POn = 0.5                      |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| ![AutoTune_Filter_DIRECT](https://user-images.githubusercontent.com/63488701/118377319-912a6d80-b59a-11eb-88b1-0db2b38c1246.gif) | ![Animation2](https://user-images.githubusercontent.com/63488701/118400578-35aabf00-b630-11eb-98b1-238e4980bacf.gif) |
| **AutoTune_Filter_REVERSE.ino    POn = 1.0**                 | **AutoTune_Filter_REVERSE.ino    POn = 0.5**                 |
| ![AutoTune_Filter_REVERSE](https://user-images.githubusercontent.com/63488701/118377326-9f788980-b59a-11eb-8198-3c55bdb65d1f.gif) | ![Animation2](https://user-images.githubusercontent.com/63488701/118400947-bc13d080-b631-11eb-9739-a3c8f41ced3e.gif) |

### Serial Printer

![image](https://user-images.githubusercontent.com/63488701/118385261-9a87fa00-b5db-11eb-86d8-5eb52d45c1ab.png)

