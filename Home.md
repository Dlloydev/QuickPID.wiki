## QuickPID with AutoTune



```
   TUNING RULE             RECOMMENED FOR
   0 ZIEGLER_NICHOLS_PI    Good noise and disturbance rejection
   1 ZIEGLER_NICHOLS_PID   Good noise and disturbance rejection
   2 TYREUS_LUYBEN_PI      Time-constant (lag) dominant processes (conservative)
   3 TYREUS_LUYBEN_PID     Time-constant (lag) dominant processes (conservative)
   4 CIANCONE_MARLIN_PI    Delay (dead-time) dominant processes
   5 CIANCONE_MARLIN_PID   Delay (dead-time) dominant processes
   6 AMIGOF_PI             TURNS CONTROLLER OFF (reserved for future version)
   7 PESSEN_INTEGRAL_PID   Similar to ZN_PID but with better dynamic response
   8 SOME_OVERSHOOT_PID    ZN_PID with lower proportional and integral gain
   9 NO_OVERSHOOT_PID      ZN_PID with much lower P,I,D gain settings
```

------

![image](https://user-images.githubusercontent.com/63488701/107686554-61a25700-6c73-11eb-90ca-8d32818fd0ac.png)

------

![image](https://user-images.githubusercontent.com/63488701/107688876-235a6700-6c76-11eb-8960-389cdb21b233.png)

------

