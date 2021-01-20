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

`POn` is the Proportional on Error weighting value (0.0-1.0). This controls the mix of Proportional on Error (PonE) and  Proportional on Measurement (PonM) that's used in the compute algorithm. Note that POn controls the PonE amount, where the remainder (1-PonE) is the PonM amount. Also, the default POn is 0 (100% PonM, 0% PonE).

![POn](https://user-images.githubusercontent.com/63488701/104958919-fe3c4680-599e-11eb-851e-73f26291d3e5.gif)

| Plot | POn  | PonE | PonM  (1-PonE) |
| ---- | ---- | ---- | -------------- |
| 1    | 1    | 1    | 0              |
| 2    | 0.67 | 0.67 | 0.33           |
| 3    | 0.33 | 0.33 | 0.67           |
| 4    | 0    | 0    | 1              |

