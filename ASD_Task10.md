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

#### Registration

![Registration](https://lh5.googleusercontent.com/EzL0LX-guxbg2_vQhkSWIti0rQ4yitbrk1NpTFPgI35qROl71LlmWvglpeXOhNL6dhXxPRa_Aq9GAEV_u9a-UUlnOVKhVq_paTyEPDnbNGbLXtcp2bs-q10eE3VyVU-Q3eO4Eo4bnrqgFou9phP42O1MMvJz6jwrnDWlMChhyv1b6IoDsLeUaqv1_rkSso4X=nw)

#### Authorization

![Authorization](https://lh5.googleusercontent.com/leiY_9385GmmW0n1N2JbobvInylIYqm4c_KPWKcnAO7Wmwd5cvAZVDkf_HIJqMWjA6--OtPBuX54s0p-I0tX5e_mEF6zvfh2E90na9s_QWrTBZUmwWNpeNX_K8ts9Wv6Xlx1qfDMpHJ2DRpLoBTC5NN8ktYZAYzfdLmm-FOsJYR9EiN_kTsvefiD6TYWsNxb=nw)

#### Profile

![Profile](https://lh4.googleusercontent.com/JUwh8CCY2ZoutH58_28H3-qAHjHTIjo6kVXkLGFEK3PwKb4P1cB7Vs4DqRKlSG_exkNSvurQ-pEX4wUMycIV2u1prMQ3MaiHe2wo6-ngx4KhyVM--8qzRC4wj0KxnYh5WF6nrM-_jd8Cb51Dj_-zxRob1NCeT-8Mt0_gkpv1wFiYTsSz_UWfyjNCzpJtFE5O=nw)

#### Query

![Query](https://lh4.googleusercontent.com/4AmRpzvm64giyGfUkG2aG_JPtGHi0JMl3V1bXdYkLFEO1pu3WZdiRPb-yYUTz8ID_o-qdPH3Cn1dpEazF_E_Jk4jF0NxKFnbeF9xTPmGntEO3IYDa3aeC461M48JsW8N3aB3rVvU9hPrSuAI63wpcwz_r30mmQjkjkbKMD-bmhyeQD_E5dIm53yC9OD65pjM=nw)

#### Database

![Database](https://lh4.googleusercontent.com/S1TdEsGpJGBcQb0nOf6Xly9FyWAfh0v7wH0d5urxAyr27YsqQpkY_CkptGs5sI_cX2Z7olWcDZ9QB8fEPu-3ROEN8imTFnx02pvqAuRzhJDvwM3uZvnl1Z49kMX2rqG5BiQW1nM0TaNN1rRa35G5SkYW8kJAe33xQSEoCWbr-cFUGMK3kBC05M1zAsHt_YIn=nw)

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