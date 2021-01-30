## QuickPID AutoTune

#### Relay Method

After doing some research on PID autotune methods, I've decided to develop a quick and simple implementation of the Relay Method that is added as a function to the QuickPID library.

#### References and Attributions

- [Arduino PID Autotune Library](http://brettbeauregard.com/blog/2012/01/arduino-pid-autotune-library/)
- [Relay Method Automates PID Loop Tuning](https://d1.amobbs.com/bbs_upload782111/files_36/ourdev_614499E39LAH.pdf)
- [RELAY METHOD ON AUTO-TUNING AUTOMATION SOLUTIONS](https://www.avrfreaks.net/sites/default/files/forum_attachments/Resumo%20Alargado%20-%20Auto-tuning%20de%20Controladores%20PID%20pelo%20m%C3%A9todo%20Relay.pdf) 

#### Theory

Refer to "Automating the tuning process" in *Relay Method Automates PID Loop Tuning*.

#### Implementation

To determine process gain or critical gain `Ku`, refer to  *b) Tuning with Relay Method* in the reference RELAY METHOD ON AUTO-TUNING AUTOMATION SOLUTIONS. 

Critical gain equation:  `Ku = 4∆ / π √ a² - ε²`

##### Setpoint (Trigger Line)

This value will be configured to a setting of 341, which is exactly 1/3 of the full scale for 10-bit ADC (1023). This way, the relay test should produce a sinusoid that's centered on this line without any bias, creating symmetric oscillations.

##### Input Filter

To greatly reduce any noise, the readings will be smoothed using a 16 sample rolling average. The filter's time lag will be small as the sample time is about 26µs using `analogReadFast()`.

##### Setpoint Hysteresis `ε`

The setpoint hysteresis `ε` will set to ±1 count = 2.

##### Output Step Size `∆`

In the last reference,  "*Influence of the amplitude of the Relay*", it was found that the controller's performance had improved by the decrease in the amplitude of the Relay (step size). For this autotune implementation, the default step size `∆` will be set to only ±2 counts = 4.

##### Input Oscillation Period

The period of the sinusoidal oscillations is called the ultimate or critical period `Tu` and is measured directly from the square wave control effort (output). The period is measured with microseconds resolution.

##### Peak Identification

Peak identification will be made easier due to the benefits of the input filter and hysteresis to preventing wild swings. The measured peak-peak `a` will be used to determine the input amplitude as the system should be stable at this point.

##### Critical Gain `Ku`

Writing the equation in Arduino gives:

```c++
  Ku = (float)(4 * outputStep * 2) / 
       (float)(3.14159 * sqrt (sq (peakHigh - peakLow) - sq (hysteresis * 2)));
```

##### Ziegler–Nichols tuning method

| Controller | Kp          | Ki               | Kd                |
| ---------- | ----------- | ---------------- | ----------------- |
| PI         | `0.45 * Ku` | `0.54 * Ku / Tu` | `0`               |
| PID        | `0.6 * Ku`  | `1.2 * Ku / Tu`  | `0.075 * Ku * Tu` |


