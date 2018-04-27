# ConnectMD API

## PAGES

* / = landing (includes sign-in)
* /signup = create new account
* /home = user dashboard (includes upcoming appts, map, etc.)
* /new-appointment = make an apointment form

## USERS

### PUT /api/user

request: JSON containing info from user form:
* email
* password (to be hashed)
* first_name
* last_name
* date_of_birth: YYYY-MM-DD
* address
* care_plan

response: http status

Creates a new user

### GET /api/user/:userid

request: none

response: JSON containing
* user_email
* first_name
* last_name
* date_of_birth
* user_address
* user_plan

## PROVIDERS

## PUT /api/provider

request: JSON containing:
* npi
* first_name
* last_name
* address
* specialty
* address

response: 200 if successful, error if not

Creates new provider

## GET /api/provider/:npi

request: none

response: JSON containing:
* npi
* first_name
* last_name
* address
* specialty
* address

## APPOINTMENTS

### PUT /api/user/:userid/appointments

request: JSON containing
* npi
* appt_date (YYYY-MM-DD HH:MM) 24hr format

response: JSON containing appointment id

### GET /api/user/:userid/appointments/

request: none

response: JSON containing all appointments for user

### DELETE /api/user/:userid/appointments/:apptid

request: none

response: http response