# Advanced Software Design 2022

## Task 10 - due 22/11/2022

### Project Description

MoniCovid is a client-server application aiming to help people track coronavirus situations on different scales. It is a website providing such opportunities as anonymously marking a user's health state regarding to COVID-19, investigating tendencies through queries to the coronavirus database and checking a percentage of infected neighbors. Consequently, MoniCovid will help not only be acknowledged of coronavirus spreading nearby, but also keep updated to the current situation worldwide.

**Team:** Aleksandra Blinova, Anastasiia Namestnik, Jasur Tursunov, Sefa Şenlik

### Use Case Diagram 

![Use case diagram](https://lh3.googleusercontent.com/pFRRfApLeh2as3f_Y_ApP4APKCa7WwTpIzNmKW-Ou4k3Dsd65hNelGeskXxIoJWFU30Uk7m5fXCH78QPQriZw3_c_PrwoIvuROlh67EV_3VE7kMPovHdYhqdVbxHq9Rf-nmPQ9H9E-l8zXMduXuWmdw4a5_x_773I2JJkHhuMQHGFXEw74XFzu2jbR0xbM6_=nw)

For more detailed use cases: http://tiny.cc/task5-docs-report

### Class Diagram

![Class diagram](https://i.ibb.co/0tM80m3/image-2022-10-06-010938868.png)

### Service Diagram

![Service diagram](https://lh6.googleusercontent.com/2Gk0-gOFZ_7ieBEhb5LCGz9Pip5zEPVuMnRHZRtVSbyYDyiANHXfEcCp8sSM1ajIqjkupfRNifzCHlI-sb1exvj7f7V523e8j8IXKXSW5m4Hkk5l3GcwZgoVOrRDfDYAt29DDAuUFEyBcjjNnd07AWL3_6l7NYCgE9AJO85oLOXNkVOXDebizxtpybjNmSfm=nw)

### Open API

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

![DataManagement API](https://lh4.googleusercontent.com/4AmRpzvm64giyGfUkG2aG_JPtGHi0JMl3V1bXdYkLFEO1pu3WZdiRPb-yYUTz8ID_o-qdPH3Cn1dpEazF_E_Jk4jF0NxKFnbeF9xTPmGntEO3IYDa3aeC461M48JsW8N3aB3rVvU9hPrSuAI63wpcwz_r30mmQjkjkbKMD-bmhyeQD_E5dIm53yC9OD65pjM=nw)

##### DataManagement API (scenario)

![DataManagement API Scenario](https://lh4.googleusercontent.com/S1TdEsGpJGBcQb0nOf6Xly9FyWAfh0v7wH0d5urxAyr27YsqQpkY_CkptGs5sI_cX2Z7olWcDZ9QB8fEPu-3ROEN8imTFnx02pvqAuRzhJDvwM3uZvnl1Z49kMX2rqG5BiQW1nM0TaNN1rRa35G5SkYW8kJAe33xQSEoCWbr-cFUGMK3kBC05M1zAsHt_YIn=nw)

### Solution stack

| Implementation            |          |
| ------------------------- | -------- |
| API Definition            | OpenAPI  |
| Connection server for API | Gunicorn |
| Application framework     | Flask    |
| Serialization             | XML      |

| Testing tools |
| ------------- |
| PyTest        |
| DbFit         |

| Operations              |                |
| ----------------------- | -------------- |
| Application initializer | Cookiecutter   |
| Code build              | PyBuilder      |
| CI/CD pipeline          | Github Actions |
| Delivery method         | Docker         |