## SQL Script
The database table data can be automatically created on your local or RDS Oracle database. First, create a user and grant it permission to create tables. Use the SQL script `SMS.sql` found in the `SMS-Staging-Management-System/UserService` repository to create the tables for the User Service. Before using the script make a schema called `'sms'` then run the `SMS.sql` file. To populate some test data for the users, cohorts, and users-cohorts tables, use the `setup.sql` file found in the `SMS-Staging-Management-System/UserService` repository.

## Environment Variables

`DB_PASSWORD: (your database password)`

`DB_USERNAME: (your database username)`

`DB_URL: jdbc:postgresql://znc.anorexicseal.com:5432/userservice`

`DB_SCHEMA: sms`

`DEPLOYMENT_STAGE: dev `