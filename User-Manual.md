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
Open terminal, copy the path of the edgeProcessor directory, enter "cd $path" to switch to edgeProcessor directory
Then enter "python3 main.py" to run the program.

# Web application

## For Developers

First, the project uses Django with MVC(MVT) architecture for the backend and HTML, CSS and Bootstrap for the frontend. Assuming you have python installed in your machine; the following are the steps that need to be taken in order to run the project on your development environment:

1) Clone the project(main branch) from its repository to your desired directory.
2) Create a python virtual environment within the parent directory of where you cloned the project and activate it once it has been created.
3) Install requirements with this command: pip install requirements.txt
4) Add missing environment variables, including the secret key to the settings file.
5) Make migrations with this command: python manage.py makemigrations.
6) Reproduce the database schemas with this command: python manage.py migrate.
7) Create a superuser with this command: python manage.py createsuperuser and enter needed information.
8) Once the superuser has been created, you start the local server with this command: python manage.py runserver, and log into your admin portal as shown below:

<img width="1680" alt="Screen Shot 2022-05-03 at 7 39 34 PM" src="https://user-images.githubusercontent.com/42876758/166608933-2f365740-7c36-4c94-b0bc-e05791011b32.png">

9) Add group Customers with all the and Administrators with their respective permissions as shown below:

#### Administrators

<img width="1680" alt="Screen Shot 2022-05-03 at 7 48 56 PM" src="https://user-images.githubusercontent.com/42876758/166609590-87feaf49-3bae-44be-b8e7-435e86c29a92.png">

#### Customers
<img width="1680" alt="Screen Shot 2022-05-03 at 7 47 19 PM" src="https://user-images.githubusercontent.com/42876758/166609607-6420459a-62da-4045-bba5-57101932b379.png">

From here, you have everything you need to add new features and improve existing ones.


## For parking lots administrators and customers

### Administrators

Assuming you have your hardware equipment set up. In order to use our product, as an administrator of a parking lot, you need to create an account on our platform. Once you create your [Smart 2 Park account](https://www.smart2park.com/users/accounts/register/), you can log in if you are not automatically logged in by the system, then you will have access to all the features you need to manage your account and the parking lots that you are responsible for on our platform as show below:

#### Registering a parking lot

<img width="1680" alt="Screen Shot 2022-05-03 at 8 36 16 PM" src="https://user-images.githubusercontent.com/42876758/166612457-f7a15440-f4f4-4600-aac3-1be7a1a90026.png">

### Customers

As a customer, you also need a [Smart 2 Park account](https://www.smart2park.com/users/accounts/register/). Once you create an account, you can log in if you are not automatically logged in by the system, then you will have access to all the features you need to manage your account, cars information, pay your due fees, etc. as shown below:

#### Registering a car

<img width="1680" alt="Screen Shot 2022-05-03 at 8 30 26 PM" src="https://user-images.githubusercontent.com/42876758/166612110-b4a51ccb-e558-44bc-8bb1-5eee10a8d91c.png">

#### Managing bills

<img width="1680" alt="Screen Shot 2022-05-03 at 9 00 18 PM" src="https://user-images.githubusercontent.com/42876758/166614067-87961f78-974d-4046-a066-1331868a3c1b.png">

As visitor to our platform, you can find parking lots on your current location and search for parking lots by name, city or zip code to get the information you need as shown below:

#### Finding parking lots nearby

<img width="1680" alt="Screen Shot 2022-05-03 at 8 50 29 PM" src="https://user-images.githubusercontent.com/42876758/166613349-6276582a-271e-423c-ab03-670ac37c64da.png">


#### Searching for parking lots by name, city or zip code

<img width="1680" alt="Screen Shot 2022-05-03 at 8 43 44 PM" src="https://user-images.githubusercontent.com/42876758/166612952-d0c8c77a-b3d1-475f-b4b9-2cffccf09d93.png">


 