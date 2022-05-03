# Pi User Manual for Parkinglot Admin (For Devs)
Libraries needed: psycopg2, alpr, picamera
Components needed: Pi, picamera, hc-sr04
Step1: add your database credentials to a file called productDB.ini with the following form:
[postgresql]
host=dburl
database=dbname
user=username
password=pw

Put this file under /edgeprocessor

Step2: use pgadmin4 to connect to the database, copy past the sql code (except for the last two lines) from "FN_parking_logic_refined.sql" and run it, this will create a function called parking_logic_refined. 

Step3: follow the next section

# Onsite system user manual for parkinglot admin (For pure user)
Assume you get all the components from us, then you need to put the camera somewhere can capture the front car plate in 1 meter. For the motion sensor, place it near the gate (either on the side so that the leftside/rightside of the car will block it when drive in front of the gate, or directly facing the car's front end). The motion sensor utilizes ultra sonic for detecting obstacles, so if you place it too high, the sound may get bounced elsewhere by the car's hood. We recommend placing it the same height as your car plate.

Assume database credentials are set up, modify main.py on the variable "plAddr" into your parkinglot address.
Then run "python3 main.py" in cli

# Web application

## For Developers

First of all, the project uses Django for the backend and HTML, CSS and Bootstrap for the frontend. Assuming you have python installed in your machine; the following are the the steps that need to be taken in order to run the project on your development environment:

#### 1) Create a python virtual environment and activate it once it has been created
#### 2) 

## For parking lots administrators and customers
 