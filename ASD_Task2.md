# Advanced Software Design 2022

## Task 2 - due 13/09/2022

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

### Similar systems
- COVIDSafe app [2]
- NHS Covid-19 [1]
- Covid-19 Tracker [1]
- Covid Symptom Tracker [1]
- TraceTogether [1]
- CDC [1]
- COVID Tracker app [3]

### Feature list  (based on role model)

Unauthorized.
1. **Registration**. Users can sign up for the app to create a personal account and get more options available.
2. **Authentication/Authorization**. Users can login after registration.
3. **View data**. All users are allowed to look through database tables performing data related to coronavirus infected cases.

Authorized.
1. Create personal account:
    1. **Mark health status**. Users can indicate if they are infected by COVID-19 or not in their personal account.
    2. **Check statistics**. Since the user chose a street of residence, one can track a percentage of coronavirus infected neighbors.
2. **Find out COVID-19 tendencies**. Users can choose a query to database from a given list to get statistical information.

Administrator.
1. **Make a query list**. Administrator can add a new query to the query list via GUI.
2. **Manage database**. Administrator has full access rights to alter the database in accordance with updated data.
3. **View all database tables**. Administrator can view all the data registered to the database, even if they are not available for the public.

### References

[1] K. O'Mallie, "19 Apps Everyone Should Have On Their Phone During Coronavirus", ELLE, 2022. [Online]. Available: https://www.elle.com/uk/life-and-culture/g31895943/coronavirus-apps/. [Accessed: 12- Sep- 2022].

[2] "COVIDSafe app", Australian Government Department of Health and Aged Care, 2022. [Online]. Available: https://www.health.gov.au/resources/apps-and-tools/covidsafe-app. [Accessed: 12- Sep- 2022].

[3] "COVID Tracker App - Ireland's Coronavirus Contact Tracing App", Covidtracker.ie, 2022. [Online]. Available: https://www.covidtracker.ie. [Accessed: 12- Sep- 2022].