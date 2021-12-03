## Change Log

#### Version 2.5.0

- Added Conditional Anti-Windup feature (issue#34) and updated documentation

#### Version 2.4.10

- Fixes derivative on error calculation (issue#32)
- Updated documentation and examples

#### Version 2.4.9

- `SetOutputLimits` now uses float type parameters to allow fine control of output limits if needed 

#### Version 2.4.8

- Fixed sign of derivative terms (issue #29)

#### Version 2.4.7

- Changed `outputSum`, `outMin`, `outMax ` and `error` variables from int to float (issue #27)
- Update condition (line 64) in `PID_RelayOutput` example (issue #25)
- Update `analogWrite.cpp` and `analogWrite.h` to version 2.0.9

#### Version 2.4.6

- Small tweak to autoTune and update dOn default

#### Version 2.4.5

- autoTune parameters `outputStep`, `hysteresis`, `Setpoint` and `Output` are now float
- minimum `outputStep` is now 0 (previously 5).

#### Version 2.4.4

- Now using 2-stage integral anti-windup strategy
- Better organized compute code
- Some cleanup and documentation updates

#### Version 2.4.3

- Update to include new library.json to see if its compatible with PlatformIO.

#### Version 2.4.2

- Update autoTune and documentation

#### Version 2.4.1

- Minor update to AutoTune, use more descriptive example file names, update documentation links.

#### Version 2.4.0

- Faster PID read-compute-write cycle (Arduino UNO): QuickPID = **51µs**, PID_v1 = **128µs**
- Updated `compute()` function
- New Variable Derivative on Error to Derivative on Measurement parameter `DOn`
- Updated PID Query Functions: `GetPterm();`  `GetIterm();`  `GetDterm();`
- Updated all examples and documentation

#### Version 2.3.4

- New `TIMER` mode examples and documentation updated
- Added `sampleTimeUs` parameter to `autoTuneConfig()` to constrain the autoTune loop speed

#### Version 2.3.3

- Added `TIMER` mode which is used when the PID compute is called by an external timer function or ISR. In this mode, the timer function and SetSampleTimeUs use the same time period value. The PID compute and timer will always remain in sync because the sample time variable and calculations remain constant.
- Added AutoTune_`TIMER` mode example.

#### Version 2.3.2

- Removed fixed point calculations as the speed benefit was very minimal.
- Prevent integral windup if output exceeds limits.
- Added  the following new functions that return the P, I and D terms of the calculation.

```c++
    float GetPeTerm();           // proportional on error component of output 
    float GetPmTerm();           // proportional on measurement component of output
    float GetIterm();            // integral component of output
    float GetDterm();            // derivative component of output
```

#### Version 2.3.1

- Resolved `Kp` windup  as noted in issue #6. Algorithm reverts to upstream library, but with fixed point math option and newer controller direction method maintained.
- Updated AutoTune examples and documentation.
- Default AutoTune  `outputStep` value in examples (and documentation) is now 5.

#### Version 2.3.0

- New AutoTune class added as a dynamic object to reduce memory if not used, thanks to contributions by [gnalbandian (Gonzalo)](https://github.com/gnalbandian). 
- AutoTune now works for a reverse acting controller.
- AutoTune configuration parameters include outputStep, hysteresis, setpoint, output, direction and printOrPlotter.
- Defined tuningMethod as an enum.
- Updated AnalogWrite methods for ESP32/ESP32-S2.

#### Version 2.2.8

- AutoTune is now independent of the QuickPID library and can be run from a sketch.  AutoTune is now non-blocking, no timeouts are required and it uses Input and Output variables directly.

#### Version 2.2.7

- Fixed REVERSE acting controller mode.
- now using src folder for source code 
- replaced defines with enumerated types and inline functions

#### Version 2.2.6

- Changed Input, Output and Setpoint parameters to float.
- Updated compatibility with the ESP32 AnalogWrite 

#### Version 2.2.2

- Added compatibility with the ESP32 Arduino framework 
- Added full featured AnalogWrite methods for ESP32 and ESP32S2

#### Version 2.2.1

- Even faster AutoTune function
- AutoTune  now determines the controllability of the process
- Added AMIGO_PID tuning rule
- Added `GetTd()` function to display dead time

#### Version 2.2.0

- Improved AutoTune function
- Added 8 tuning rules
- Added `GetKu()` function to display ultimate gain
- Added `GetTu()` function to display ultimate period (time constant)
- Updated example and documentation

#### Version 2.1.0

- Added AutoTune function and documentation

- Added AutoTune_RC_Filter example and documentation

#### Version 2.0.5

- Added MIT license text file
- POn defaults to 1

#### Version 2.0.4

- Added `QuickPID_AdaptiveTunings.ino`, `QuickPID_Basic.ino`, `QuickPID_PonM.ino` and `QuickPID_RelayOutput.ino` to the examples folder.
- `QuickPID_RelayOutput.ino` has the added feature of `minWindow` setting that sets the minimum on time for the relay.

#### Version 2.0.3

- Initial Version 
