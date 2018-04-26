User Table
* id Integer Not null
* email string Not null
* password string Not null
* First name string Not null
* Last name string Not null
* DOB string Not null
* Address string Not null
* Plan string Not null

Provider Table

NPI #
Integer 
Not null
First name
string
Not null
Last name
string
Not null
Address
string
Not null
Specialty
string
Not null
Phone
string
Not null

Appointment Table

ID
Integer 
Not null
User ID
Integer
Foreign Key
NPI
string
Not null
Timestamp
date
Not null
Appt date
date
Not null
