# Advanced Software Design 2022

## Task 10 - due 8/11/2022

### Project Description

MoniCovid is a client-server application aiming to help people track coronavirus situations on different scales. It is a website providing such opportunities as anonymously marking a user's health state regarding to COVID-19, investigating tendencies through queries to the coronavirus database and checking a percentage of infected neighbors. Consequently, MoniCovid will help not only be acknowledged of coronavirus spreading nearby, but also keep updated to the current situation worldwide.

**Team:** Aleksandra Blinova, Anastasiia Namestnik, Jasur Tursunov, Sefa Şenlik

### Use Case Diagram 

![Use case diagram](https://lh3.googleusercontent.com/pFRRfApLeh2as3f_Y_ApP4APKCa7WwTpIzNmKW-Ou4k3Dsd65hNelGeskXxIoJWFU30Uk7m5fXCH78QPQriZw3_c_PrwoIvuROlh67EV_3VE7kMPovHdYhqdVbxHq9Rf-nmPQ9H9E-l8zXMduXuWmdw4a5_x_773I2JJkHhuMQHGFXEw74XFzu2jbR0xbM6_=nw)

For more detailed use cases: http://tiny.cc/task5-docs-report

### Updated Service Diagram

![Updated Service Diagram](https://lh4.googleusercontent.com/6jL6vMWL48AuWQqL0FFwmSxxSQ-OyfTnMVol-uBVvYdfze43Onuu7iCXg5ktQn4Or-NKxQxOqUE-OcqHjpgnR3vwv-SppsOFuWyas6dSfAwJXDUjJnVDbIKE7fxvHU2xeIIkSDhtugKaA6DwJJlLGojcNrYjtmvpscL_yD7tQGJoZ40Xf9Cqf3XRfdQ3j9JW=nw)

### WorldStatistics Microservice

#### Class Diagram

![WorldStatistics - Class Diagram](https://lh4.googleusercontent.com/XBLep6-XzP_kglgB63fdAPKiyJJU-tIqHVUp4e_p0P_JXOJkH8oY9gDQPdDrpgvN5DztbakG7Zl7rWs7p89nCpC_764bcj9jVOcwqDFqT9zFiSypPnOlE49__JwUgvq3eCMG8IAYvhWcwxM6DRQLUZ4Qdjcr6bLpJQ7OvR-G0XlzdylMwRkbv94jKlB2LW0W=nw)

#### Physical Schema

![WorldStatistics - Physical Schema](https://lh3.googleusercontent.com/FSWsNaBk3VUXMG6Y_WJ_fuksl3TUcrrngsHSQ6cfahv8KuJyIQmSgPrH28U4w47JthhRL_3bB7Yqsfaxe9qNG7pzTTdJsONyggKHsdXalpTpIGEtN3Arwt_9yY6tkrS_emnq5iHsozmsKAP1dB9QLys-655A_q5vbD1fAXD60KAhRz-m2FUf1BidIeOUaw_J=nw)

### NeighborhoodStatistics Microservice

#### Class Diagram

![NeighborhoodStatistics - Class Diagram](https://lh4.googleusercontent.com/iLB9mdhWvJ970iF1OtN8J73nMLlyAtYQz8Ht3Oun26TsGBMbjG0Vo_T1oKqRRMr7wXXS6h2Zjz9_K0hy0ju2OAk-8Nhqs8b455yOGEdrLRZPeFPIT9C1YLM0PYeNf9mACoqrNQxbAw_O3eJ4-cda8PTaXlofAPmaKvy7Yz7F8P01PtK9n2PWp_KTqmvsRC1e=nw)

#### Physical Schema

![NeighborhoodStatistics - Physical Schema](https://lh4.googleusercontent.com/FlLlYY007o1Ok_62q0-8b611qEIdEpUXU_19Z3AXork5xx0GRlPBfW-U32bX4f9pGj0Ef7kNXL6w8nNjPKAsyTpAdGR5qTkxNgWfCZqHaZ3kwc0sscYkH1pFce-xpWZajvXaSZ-kxT5sHcXAtnqL68V7NdUcpfiVhlk8yceOLzU18T6R51-OTtA99-wN67Y0=nw)

### DataManagement Microservice

#### Class Diagram

![DataManagement - Class Diagram](https://lh4.googleusercontent.com/XBLep6-XzP_kglgB63fdAPKiyJJU-tIqHVUp4e_p0P_JXOJkH8oY9gDQPdDrpgvN5DztbakG7Zl7rWs7p89nCpC_764bcj9jVOcwqDFqT9zFiSypPnOlE49__JwUgvq3eCMG8IAYvhWcwxM6DRQLUZ4Qdjcr6bLpJQ7OvR-G0XlzdylMwRkbv94jKlB2LW0W=nw)

#### Physical Schema

![DataManagement - Physical Schema](https://lh4.googleusercontent.com/XBLep6-XzP_kglgB63fdAPKiyJJU-tIqHVUp4e_p0P_JXOJkH8oY9gDQPdDrpgvN5DztbakG7Zl7rWs7p89nCpC_764bcj9jVOcwqDFqT9zFiSypPnOlE49__JwUgvq3eCMG8IAYvhWcwxM6DRQLUZ4Qdjcr6bLpJQ7OvR-G0XlzdylMwRkbv94jKlB2LW0W=nw)

### UserDataService Microservice

#### Class Diagram

![UserDataService - Class Diagram](https://lh4.googleusercontent.com/XBLep6-XzP_kglgB63fdAPKiyJJU-tIqHVUp4e_p0P_JXOJkH8oY9gDQPdDrpgvN5DztbakG7Zl7rWs7p89nCpC_764bcj9jVOcwqDFqT9zFiSypPnOlE49__JwUgvq3eCMG8IAYvhWcwxM6DRQLUZ4Qdjcr6bLpJQ7OvR-G0XlzdylMwRkbv94jKlB2LW0W=nw)

#### Physical Schema

![UserDataService - Physical Schema](https://lh4.googleusercontent.com/XBLep6-XzP_kglgB63fdAPKiyJJU-tIqHVUp4e_p0P_JXOJkH8oY9gDQPdDrpgvN5DztbakG7Zl7rWs7p89nCpC_764bcj9jVOcwqDFqT9zFiSypPnOlE49__JwUgvq3eCMG8IAYvhWcwxM6DRQLUZ4Qdjcr6bLpJQ7OvR-G0XlzdylMwRkbv94jKlB2LW0W=nw)