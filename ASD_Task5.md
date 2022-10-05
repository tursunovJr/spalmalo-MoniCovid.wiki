# Advanced Software Design 2022

## Task 5 - due 04/10/2022

### Product name

MoniCovid

### List of team members
- Aleksandra Blinova
- Anastasiia Namestnik
- Jasur Tursunov
- Sefa Shenlik

### Product description

Nowadays, viruses appear to raise one of the most crucial problems mankind has to face.
Outburst of coronavirus infection heaving lasted for approximately two years and a half (2019-2022) strengthened the need of monitoring individual’s health so that one keeps safe.
MoniCovid is a client-server application aiming to help people track coronavirus situations on different scales.
It is a website providing such opportunities as anonymously marking a user's health state regarding to COVID-19, investigating tendencies through queries to the coronavirus database and checking a percentage of infected neighbors.
Consequently, MoniCovid will help not only be acknowledged of coronavirus spreading nearby, but also keep updated to the current situation worldwide.

### Use case diagram

![Use case diagram](https://i.ibb.co/jw8Sqt5/image-2022-10-05-092317418.png)

For more detailed use cases: http://tiny.cc/task5-docs-report

### Class candidates (problem domain)

| Candidate    | Criteria | Stored Information                             | Operations     |
| ------------ | -------- | ---------------------------------------------- | -------------- |
| User         | T        |                                                |                |
| Account      | SIAUT    | User, Address                                  | Create, Update | 
| Address      | SAU      | Street, House                                  | Choose         |
| Query        | SU       | SQL Query                                      |                |
| Patient      | SAUT     | Personal data, Location, Symptom, HealthStatus |                |
| Location     | SAU      | Country, Province/City                         |                |
| Symptom      | SU       | Symptom                                        |                |
| HealthStatus | SU       | Status of health                               | Mark           |
| Role         | SAU      | Name, Description                              |                |
| ListQuery    | SU       | Queries                                        | Choose         |

### Domain model diagram. Class diagram
![Class diagram](https://i.ibb.co/0tM80m3/image-2022-10-06-010938868.png)