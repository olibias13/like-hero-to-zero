# Like Hero To Zero

## What it does

A Java web application that shows CO2 emissions by country. I built this prototype as a case study for my Computer Science degree at IU (course IPWA02-01, Java EE).

- **Public area:** choose a country and see its latest CO2 value, no login needed.
- **Login area:** scientists can add new values or correct existing ones.

The user interface is in German.

## Built with

- Java 17, Maven
- JSF (Jakarta Faces 4) with CDI and PrimeFaces
- JPA with Hibernate
- MySQL 8.4
- Tomcat 10.1

## How to run it

1. Install MySQL, replace the password placeholder in `database/setup.sql` and run the script.
2. Copy `src/main/resources/db.properties.example` to `db.properties` in the same folder and enter your database user and password.
3. Import the project as a Maven project and run it on Tomcat 10.1.
4. On the first start, the app imports the data from `src/main/resources/data/co2-emissions.csv`.
5. Open http://localhost:8080/like-hero-to-zero/

### Demo account

| Username   | Password   |
| ---------- | ---------- |
| `forscher` | `demo1234` |

> **Note:** This account is for local testing only.

## Security

- Passwords are stored as salted PBKDF2 hashes, never in plain text.
- Database queries use parameters to prevent SQL injection.
- The session ID changes after login to prevent session fixation.
- A filter redirects visitors who are not logged in from `/admin/*` to the login page.

## Data

Our World in Data, CO2 and greenhouse gas emissions (unit: million tonnes of CO2).