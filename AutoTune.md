## QuickPID AutoTune

#### Relay Method

After doing some research on PID auto-tune methods, I've decided to develop a quick and simple implementation of the Relay Method that is added as a function to the QuickPID library.

#### References and Attributions

- [Arduino PID Autotune Library](http://brettbeauregard.com/blog/2012/01/arduino-pid-autotune-library/)
- [Relay Method Automates PID Loop Tuning](https://d1.amobbs.com/bbs_upload782111/files_36/ourdev_614499E39LAH.pdf)
- [RELAY METHOD ON AUTO-TUNING AUTOMATION SOLUTIONS](https://www.avrfreaks.net/sites/default/files/forum_attachments/Resumo%20Alargado%20-%20Auto-tuning%20de%20Controladores%20PID%20pelo%20m%C3%A9todo%20Relay.pdf) 

#### Theory

Refer to "Automating the tuning process" in *Relay Method Automates PID Loop Tuning"* and "*RELAY METHOD ON AUTO-TUNING AUTOMATION SOLUTIONS*".

Measurement speed is quite fast as it's based on 2 measurement cycles (oscillations) only. Improved performance is obtained by using only ±1 count  step and hysteresis values. This creates a control effort that's as minimal as possible.

#### Implementation

At this point, you're probably wondering how anything accurate can be discerned from applying only a ±1 count step change in output, then looking for only a 1 count change in ADC reading.  Especially, when looking at a scope trace, most all that can be seen is noise. Well, it's a combination of the following settings and details that make this possible:

1. #####  While Loops with Timeout

   To ensure that complete attention is paid to the AutoTune process, a while loop with timeout is used in the functions to stabilize the reading at the setpoint and to minimally stepUp and stepDown the output. 

2. ##### Measurement of the Input

   If available, the `analogReadFast()` function is used to take the input readings quickly (26µs/reading). This is smoothed by a rolling average (16 value) software filter. A reasonable overall measurement period (response time) of about 26.7ms is created by adding a 1667µs delay between each reading.

3. ##### Relay Control Settings

   Both `outputStep` and `hysteresis` are set to ±1 count which is the minimal settings possible. Note that this creates a control effort that's actually 4x greater than the hysteresis level because the `outputStep` is controlled by 8-bit PWM while the Input is measured using 10-bit ADC. Note that the hysteresis level is already scaled to 10-bit. Also note that from the last reference paper, it was found that the controller was improved by decreasing the amplitude of the relay (output step-step) from 25% to 15% of the control range. Here, AutoTune uses only ±1 step = 2/255 = 0.8% of the control range. 
   
4. ##### Setpoint

   The `Setpoint` level (341) is set to exactly 1/3 of the ADC maximum limit. This value (and 2/3) are unique to both 8-bit and 10-bit values as the 8-bit PWM can control to exact integer values when read by the ADC. That is, 1/3 output (85 PWM) will result in exactly 1/3 Input (341 ADC) without error. This eliminates the need to adjust for the output bias and results in the most symmetric oscillations possible around the setpoint.

5. ##### Hysteresis and Noise

   With `hysteresis` set to ±1 count, this results in comparison levels of 342 during step up and 340 during step down (0.2% of the input range). Measured noise on the ADC input is reduced by the rolling average filter. Note that most of the noise seen by an external device isn't seen by the ADC because it's mostly created by the MCU and is synchronous to its clock.

6. ##### Stabilizing the Input

   An AutoTune test begins by first stabilizing the Input to 1/3 (341). First, coarse control brings the input quickly to 1/3 by setting the output to 2/3 or 0. When the input just crosses the setpoint, then fine adjust begins by only changing the output by `outputStep + 1`  or `outputStep - 1`. Now, as the input just crosses the setpoint, the relay oscillation test begins.

7. ##### Peak Identification

   For peak identification of the `peakHigh` and `peakLow` values, the input is monitored continuously during the stepUp and stepDown functions. Since the peak values are based on a 16 sample average, floats are used to preserve accuracy. The peaks are the min/max values over 1-cycle or oscillation.

8. ##### Ultimate Period

   To accurately determine the ultimate period `Tu`, microsecond timing is used. As the input just passes 342 during the first stepUp command, the microsecond time reading is stored in the `t2` variable. At this point, a stepDown command is run. For the second stepUp command, the `t3` variable is updated. Now the ultimate period `Tu` is calculated using:

   ```c++
   Tu = (float)(t3 - t2) / 1000000.0;
   ```

9. ##### Ultimate Gain

   To accurately determine the ultimate gain `Ku`, four different microsecond timing values are recorded. `t0` is the start time, `t1` is to determine dead time `td`, `t2` is at or near the first peak high value and `t3` is at or near the second peak high value which is the end of one oscillation. Also, the hysteresis (at 342 and 340) is accounted for in the following ultimate gain calculation:

   ```c++
   Ku = (float)(4 * outputStep * 2) / (float)(3.14159 * sqrt (sq (peakHigh - peakLow) - sq (hysteresis)));
   ```

![image](https://user-images.githubusercontent.com/63488701/108112001-8166c000-7063-11eb-99a6-d5f9ea17b2c8.png)

#### Tuning Rules

For the various tuning rules available, most resources only specify the formulas for `Kp`, `Ti` and `Td`. The following tuning rule table is a summary and shows the calculations used to derive `Ki` and `Kd` which are required for the AutoTune function.

| #    | Control Type        | Kp                          | Ti                                     | Td                        | Ki = Kp / Ti  | Kd = Td Kp  |
| ---- | ------------------- | --------------------------- | -------------------------------------- | ------------------------- | ------------- | ----------- |
| 0    | ZIEGLER_NICHOLS_PI  | 0.454 Ku                    | Tu / 1.2                               | 0                         | 0.545 Ku / Tu | 0           |
| 1    | ZIEGLER_NICHOLS_PID | 0.588 Ku                    | Tu / 2                                 | Tu / 8                    | 1.176 Ku / Tu | 0.075 Ku Tu |
| 2    | TYREUS_LUYBEN_PI    | 0.313 Ku                    | 2.2 Tu                                 | 0                         | 0.142 Ku / Tu | 0           |
| 3    | TYREUS_LUYBEN_PID   | 0.454 Ku                    | 2.2 Tu                                 | Tu / 6.3                  | 0.206 Ku / Tu | 0.072 Ku Tu |
| 4    | CIANCONE_MARLIN_PI  | 0.303 Ku                    | Tu / 4                                 | 0                         | 1.212 Ku / Tu | 0           |
| 5    | CIANCONE_MARLIN_PID | 0.303 Ku                    | Tu / 4.4                               | Tu / 8.1                  | 1.333 Ku / Tu | 0.037 Ku Tu |
| 6    | AMIGO_PID           | (0.2 + 0.45 (Tu / td)) / Ku | ((0.4 td + 0.8 Tu) / (td + 0.1 Tu)) td | 0.5 td Tu / (0.3 td + Tu) | Kp / Ti       | Td Kp       |
| 7    | PESSEN_INTEGRAL_PID | 0.700 Ku                    | Tu / 2.5                               | Tu / 6.67                 | 1.750 Ku / Tu | 0.105 Ku Tu |
| 8    | SOME_OVERSHOOT_PID  | 0.333 Ku                    | Tu / 2                                 | Tu / 3                    | 0.667 Ku / Tu | 0.111 Ku Tu |
| 9    | NO_OVERSHOOT_PID    | 0.200 Ku                    | Tu / 2                                 | Tu / 3                    | 0.400 Ku / Tu | 0.067 Ku Tu |

#### Tuning Table

The tuning table (2D array) used in AutoTune stores the required values multiplied by 1000 so they can be expressed as an integer.

```c++
  const int Rule[10][3] =
  { //ckp,  cki, ckd x 1000
    { 450,  540,   0 },  // ZIEGLER_NICHOLS_PI
    { 600, 1176,  75 },  // ZIEGLER_NICHOLS_PID
    { 313,  142,   0 },  // TYREUS_LUYBEN_PI
    { 454,  206,  72 },  // TYREUS_LUYBEN_PID
    { 303, 1212,   0 },  // CIANCONE_MARLIN_PI
    { 303, 1333,  37 },  // CIANCONE_MARLIN_PID
    {   0,    0,   0 },  // AMIGO_PID
    { 700, 1750, 105 },  // PESSEN_INTEGRAL_PID
    { 333,  667, 111 },  // SOME_OVERSHOOT_PID
    { 200,  400,  67 },  // NO_OVERSHOOT_PID
  };
  const byte ckp = 0, cki = 1, ckd = 2; // c = column
```

#### Tuning Parameters

Once `Ku`, `Tu` and `td` are determined by AutoTune, the `kp`, `ki` and `kd` parameters are calculated as follows:

```c++
  if (tuningRule == 6) { //AMIGO_PID
    (td < readPeriod) ? td = readPeriod : td = td;
    kp = (0.2 + 0.45 * (Tu / td)) / Ku;
    float Ti = (((0.4 * td) + (0.8 * Tu)) / (td + (0.1 * Tu)) * td);
    float Td = (0.5 * td * Tu) / ((0.3 * td) + Tu);
    ki = kp / Ti;
    kd = Td * kp;
  } else { //other rules
    kp = Rule[tuningRule][ckp] / 1000.0 * Ku;
    ki = Rule[tuningRule][cki] / 1000.0 * Ku / Tu;
    kd = Rule[tuningRule][ckd] / 1000.0 * Ku * Tu;
  }
```

#### Controllability of the process

AutoTune determines the deadtime which is used in the AMIGO_PID tuning rules a and also to determine [how difficult](https://blog.opticontrols.com/wp-content/uploads/2011/06/td-versus-tau.png) the process is to control. See the [AutoTune RC Filter](https://github.com/Dlloydev/QuickPID/wiki/AutoTune_RC_Filter) example.