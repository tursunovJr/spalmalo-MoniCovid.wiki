# Advanced Software Design 2022

## Task 11 - due 6/12/2022

### Project Description

MoniCovid is a client-server application aiming to help people track coronavirus situations on different scales. It is a website providing such opportunities as anonymously marking a user's health state regarding to COVID-19, investigating tendencies through queries to the coronavirus database and checking a percentage of infected neighbors. Consequently, MoniCovid will help not only be acknowledged of coronavirus spreading nearby, but also keep updated to the current situation worldwide.

**Team:** Aleksandra Blinova, Anastasiia Namestnik, Jasur Tursunov, Sefa Şenlik

### Use Case Diagram 

![Use case diagram](https://lh3.googleusercontent.com/pFRRfApLeh2as3f_Y_ApP4APKCa7WwTpIzNmKW-Ou4k3Dsd65hNelGeskXxIoJWFU30Uk7m5fXCH78QPQriZw3_c_PrwoIvuROlh67EV_3VE7kMPovHdYhqdVbxHq9Rf-nmPQ9H9E-l8zXMduXuWmdw4a5_x_773I2JJkHhuMQHGFXEw74XFzu2jbR0xbM6_=nw)

For more detailed use cases: http://tiny.cc/task5-docs-report

### Updated Service Diagram

![Updated Service Diagram](https://lh4.googleusercontent.com/6jL6vMWL48AuWQqL0FFwmSxxSQ-OyfTnMVol-uBVvYdfze43Onuu7iCXg5ktQn4Or-NKxQxOqUE-OcqHjpgnR3vwv-SppsOFuWyas6dSfAwJXDUjJnVDbIKE7fxvHU2xeIIkSDhtugKaA6DwJJlLGojcNrYjtmvpscL_yD7tQGJoZ40Xf9Cqf3XRfdQ3j9JW=nw)

### Microservices

#### WorldStatistics Microservice

##### Class Diagram

![WorldStatistics - Class Diagram](https://lh4.googleusercontent.com/XBLep6-XzP_kglgB63fdAPKiyJJU-tIqHVUp4e_p0P_JXOJkH8oY9gDQPdDrpgvN5DztbakG7Zl7rWs7p89nCpC_764bcj9jVOcwqDFqT9zFiSypPnOlE49__JwUgvq3eCMG8IAYvhWcwxM6DRQLUZ4Qdjcr6bLpJQ7OvR-G0XlzdylMwRkbv94jKlB2LW0W=nw)

##### Physical Schema

![WorldStatistics - Physical Schema](https://lh3.googleusercontent.com/FSWsNaBk3VUXMG6Y_WJ_fuksl3TUcrrngsHSQ6cfahv8KuJyIQmSgPrH28U4w47JthhRL_3bB7Yqsfaxe9qNG7pzTTdJsONyggKHsdXalpTpIGEtN3Arwt_9yY6tkrS_emnq5iHsozmsKAP1dB9QLys-655A_q5vbD1fAXD60KAhRz-m2FUf1BidIeOUaw_J=nw)

#### NeighborhoodStatistics Microservice

##### Class Diagram

![NeighborhoodStatistics - Class Diagram](https://lh4.googleusercontent.com/iLB9mdhWvJ970iF1OtN8J73nMLlyAtYQz8Ht3Oun26TsGBMbjG0Vo_T1oKqRRMr7wXXS6h2Zjz9_K0hy0ju2OAk-8Nhqs8b455yOGEdrLRZPeFPIT9C1YLM0PYeNf9mACoqrNQxbAw_O3eJ4-cda8PTaXlofAPmaKvy7Yz7F8P01PtK9n2PWp_KTqmvsRC1e=nw)

##### Physical Schema

![NeighborhoodStatistics - Physical Schema](https://lh4.googleusercontent.com/FlLlYY007o1Ok_62q0-8b611qEIdEpUXU_19Z3AXork5xx0GRlPBfW-U32bX4f9pGj0Ef7kNXL6w8nNjPKAsyTpAdGR5qTkxNgWfCZqHaZ3kwc0sscYkH1pFce-xpWZajvXaSZ-kxT5sHcXAtnqL68V7NdUcpfiVhlk8yceOLzU18T6R51-OTtA99-wN67Y0=nw)

#### DataManagement Microservice

##### Class Diagram

![DataManagement - Class Diagram](https://lh5.googleusercontent.com/SSjU1OmvHJjaA5yfOh8ZPY3FoAgpGlmez2mC2cT9wEukfUu6t-R8OYsaSY43CWbk_l4XNj9nw9e2bsX3FpHllEDmz-LmZXPlFeW7pt3ULgQvPhJlSQ9D-pIYJlFzztmEc8RGf7gZFFsAxNkKTUn51iWiJ2y7p9d3UWdi3RfxII1fuakru_KlPn6Q31RFnnE_=nw)

##### Physical Schema

```sql
CREATE TABLE IF NOT EXISTS log(
  id INT PRIMARY KEY,
  date DATE DEFAULT NULL,
  level VARCHAR(64) DEFAULT NULL,
  logText VARCHAR(64) DEFAULT NULL,
  exception VARCHAR(64) DEFAULT NULL,
  className VARCHAR(64) DEFAULT NULL
  );
```

![DataManagement - Physical Schema](https://lh6.googleusercontent.com/Fu0-rYomV813DQ6EOG7CkDbnfVMZg4qjpAJg1MWCgDKRv3C6CYXiZ-nDlFh9VLgtFIAp5W1lelnIvNpuCKAnYgNK7zBVWCWHkPEk8Ueo-u30DfiP8TM-YuU_QR2U5-3NKwxu47P0p1fEDmTNt1wC8YtsdhU8m_C1Ah7tzRNQ1Bv2trXw0UD9ritPXesQv29z=nw)

#### UserDataService Microservice

##### Class Diagram

![UserDataService - Class Diagram](https://lh5.googleusercontent.com/qlTCTCHledJ8gDo-poiRHGW8qGXAUgzVfBKeVUvNgQt47pGtrjPffDQrC6MsPofTl6leX_HdppVS1aygnOo3U-Ts4J1seJdbmMPh73ubcdmPK6f_xZ6EeOjhxodAlKW2Tfo7bmt-DVb-7O8Cq3V2UZVmQNkZWapOIimn0clzczRD_zil7qdyCIHY-3UNhF99=nw)

##### Physical Schema

![UserDataService - Physical Schema](https://lh3.googleusercontent.com/hZQd6ADs2q4FPOMEsiDSbRC9EkfZe1c8Z3CkgpYb7ZrWTBRxRFJYqzuVT2z4seOZz3zLTnW0zXtXgUHNuVI59nwJyVCL67vA5SOkYVUXdwhOE4vxpW_fOKMJvYF_85WPKrmeDTyw6N6gVGDQC3tc-NEy0jA4lUXAUdueVlX3cv19ZTmYQIZEqO00ti9xD2iX=nw)

### API Usage

#### UserDataService API

![UserDataService API](https://lh6.googleusercontent.com/I3i9XrM1JC1y2LQ9Yj4iwxu5aCXAh-qkea6yV7utskWiS6BnYU7FqPGh5yVMZqf3RNqJx4ISPz_CWqM3dEBhKBm6d-LWn8ecJ_zVTD5Xjf_9rRTlFjI7ny1k8OayNMnuU2JbCrPRVRil4_6hilIjSxHiHQ=nw)

##### UserDataService API (scenario)

![UserDataService API Scenario](https://lh4.googleusercontent.com/QhATIK9rnN09Dv9M2fGkyJ8ZF9zpKLWnnTzPieSyUMzj0ssDtlk8J48eDg9Zf44k233hgM7kyd_rT1ReV6jP6sNcuTi8_ie3F4QBSXANSAw80eUrQVG5dIDbe99LUM_XsZUMfIol9DYVo6cno84br6ixVQ=nw)

#### NeighborhoodStatistics API

![NeighborhoodStatistics API - 1](https://lh4.googleusercontent.com/kg7Fv3fjmQah9ygeNuXp4CptskcJmgawAuWo03rskD9_7Y400FiZs7DNeq_Pct3KMIWN4_OIeAtdoqBfOo3kc-nbZTcF59oTEKWshFVtlzgQ6nedXXj-WPPcojYS4hVPRir3y1yaEN82mjkMi4A--lqRRA=nw)

![NeighborhoodStatistics API - 2](https://lh6.googleusercontent.com/xGAhqROtjKoVkd7MYP8nOnbZEJ-BrlJzAiGtpoIEN_5tHkg91MM2VSwfgZRxMW_xrxa9oTSIYcxXuJLkMjWtpdAM7idsBBE0_09r2zSJUWcTbafv7JLu5ZcOmxHjEzxWvUYdvrCE-1yeW8Nmkk92GEV45g=nw)

#### WorldStatistics API

![WorldStatistics API](https://lh6.googleusercontent.com/Y0rjgmsn-dm5AAZinZJhr4k6iiU9Teqzza34dabFsjlfRrVXIoCsqgabWUjKsAh0lqLGNYbjd5cXR2lPgdQnoTw1PJaRYGQksNiE1FGnb0o2KtwSMXTPXxQEi0BT1a1rBAgNxDEua9YGklfqw-lTyXiumQ=nw)

##### WorldStatistics API (scenario)

![WorldStatistics API Scenario](https://lh3.googleusercontent.com/raaR7e3_1OeVKIQnL0VYTvfhNhlexVfH69W58TvimG5xiW91rzG-OsOG9msKLpCE00Cvn0SBnelOhhjsLi1YH__IV_Y3WKl_fGzM1QMnullR1MEmgA8-Y0IeIkp7i4V3YFZv7tWy1UsgE9fUDZ5Ril254w=nw)

#### DataManagement API

![DataManagement API](https://lh3.googleusercontent.com/wZCueVW2_xbWluQzCjrXA9_87hsZucaYjKjYlE0Ri-cJ7-P3LdvOqCeq6H7TSU-G9PJBT_lkHCFTHAx-UbYXomxThKxLt6vsMcgyJsDDp9ZU6rz4iiVWajDmalfpj4RutOIqyYY49xrGiOy0B_8YorTiuQ=nw)

##### DataManagement API (scenario)

![DataManagement API Scenario](https://lh5.googleusercontent.com/Lqde_7WWM2JQfXKY09Xi_bBO1do4leQCDMcjWrKOAhjmto-6dm0iBDY9qtK7hxSArqDucT07IePJ7bWnyb549PbzdL3Gf3wnT3y7J3Yzn6H5L98oA_MDF1A_xJW3T1z0xKQjWjSR6zQHaNWgRilbEJx66A=nw)

#### Teamwork

- Aleksandra Blinova - NeighborhoodStatistics DB
- Anastasiia Namestnik - DataManagement DB
- Jasur Tursunov - UserDataService DB
- Sefa Şenlik - WorldStatistics DB