# Advanced Software Design 2022

## Task 9 - due 8/11/2022

### Project Description

MoniCovid is a client-server application aiming to help people track coronavirus situations on different scales. It is a website providing such opportunities as anonymously marking a user's health state regarding to COVID-19, investigating tendencies through queries to the coronavirus database and checking a percentage of infected neighbors. Consequently, MoniCovid will help not only be acknowledged of coronavirus spreading nearby, but also keep updated to the current situation worldwide.

**Team:** Aleksandra Blinova, Anastasiia Namestnik, Jasur Tursunov, Sefa Şenlik

### Use Case Diagram 

![Use case diagram](https://lh3.googleusercontent.com/pFRRfApLeh2as3f_Y_ApP4APKCa7WwTpIzNmKW-Ou4k3Dsd65hNelGeskXxIoJWFU30Uk7m5fXCH78QPQriZw3_c_PrwoIvuROlh67EV_3VE7kMPovHdYhqdVbxHq9Rf-nmPQ9H9E-l8zXMduXuWmdw4a5_x_773I2JJkHhuMQHGFXEw74XFzu2jbR0xbM6_=nw)

For more detailed use cases: http://tiny.cc/task5-docs-report

### Event Storming

![Event storming](https://lh3.googleusercontent.com/EU02UZ8LlSNLamCbpnnS289J_sHVcegbZwmzPkQ-AAdIxqYFMXCcnD2onv8i9cV7SxLn2RgXYI9Y98OGiE21ogRNxoIN_MtmOq41RIpmiqRt3JVMjWVmHTiBQ2mWZXD57ElEfa2yZF7KWYSCBkm0w1C7OPp4uDtldOrzwQcZ-4izz0uyBRqIjL1V7yp4qJNx=nw)

[Event Storming - Miro Board](https://miro.com/app/board/uXjVPD1DH84=/)

### Class Diagram

![Class diagram](https://i.ibb.co/0tM80m3/image-2022-10-06-010938868.png)

### Service Diagram

![Service diagram](https://lh6.googleusercontent.com/2Gk0-gOFZ_7ieBEhb5LCGz9Pip5zEPVuMnRHZRtVSbyYDyiANHXfEcCp8sSM1ajIqjkupfRNifzCHlI-sb1exvj7f7V523e8j8IXKXSW5m4Hkk5l3GcwZgoVOrRDfDYAt29DDAuUFEyBcjjNnd07AWL3_6l7NYCgE9AJO85oLOXNkVOXDebizxtpybjNmSfm=nw)

### Traceability

| Microservice (Component) | Resource (Interface)    | Domain classes | Use Case |
| ------------------------ | ----------------------- | ------------------------------------------------- | -------- |
| NeighborhoodStatistics   | INeighborhoodStatistics | HealthTech, Address                               | Check statistics |
| WorldStatistics          | IWordStatistics         | ListQuery, Query                                  | Get statistical information    |
| DataManagement           | IDataManagement         | QueryExecutor, Patient, Symptom, Location, Status | Manage DB |
| User                     | IUser                   | User, Account, HealthStatus                       | Create personal account • Mark health status • Check statistics |
| Admin                    | IAdmin                  | User, Query, ListQuery                            | Manage DB • View all DB tables • Make a query list |

### Expected Technology

- PostgreSQL
- Flask
- Python
- HTML/CSS/JS