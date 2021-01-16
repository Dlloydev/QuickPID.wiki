## QuickPID RC Filter



### Circuit

![Capture](https://user-images.githubusercontent.com/63488701/104814833-def6bb00-57de-11eb-8bd9-953bebc90523.PNG)

### Plots

| Kp = 2.0, Ki = 15.0, Kd = 0.05, POn = 1.0;                   | Kp = 2.0, Ki = 15.0, Kd = 0.05, POn = 0.67;                  |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| ![image](https://user-images.githubusercontent.com/63488701/104816172-57fa1080-57e7-11eb-9113-8195539563fd.png) | ![image](https://user-images.githubusercontent.com/63488701/104815296-a7d5d900-57e1-11eb-9ff8-57b67febd1bc.png) |
| **Kp = 2.0, Ki = 15.0, Kd = 0.05, POn = 0.33;**              | **Kp = 2.0, Ki = 15.0, Kd = 0.05, POn = 0.0;**               |
| ![image](https://user-images.githubusercontent.com/63488701/104815359-0307cb80-57e2-11eb-80be-171f2df7cd81.png) | ![image](https://user-images.githubusercontent.com/63488701/104815386-38141e00-57e2-11eb-88fa-b4e4005a113a.png) |

#### POn

Valid range is 0.0 to 1.0. This parameter controls the setpoint weighting of Proportional on Error (PonE) to Proportional on Measurement (PonM).

- **POn = 1:**       100% Proportional on Error, 0% Proportional on Measurement
- **POn = 0.67:**   67% Proportional on Error, 33% Proportional on Measurement 
- **POn = 0.33:**   33% Proportional on Error, 67% Proportional on Measurement 
- **POn = 0:**	     0% Proportional on Error, 100% Proportional on Measurement 



