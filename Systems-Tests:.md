# Hardware Systems Tests:
## A camera shall take pictures of vehicle license plates upon entry and exit of the parking lot 
This test may be performed with or without a vehicle for convenience. In the case that this test is performed without a vehicle, note that obviously the system shall not return a license plate.
| Test Step | Results |
| ------------- | ------------- |
| Run setup procedures to get the system into a known starting state  | Content Cell  |

## The system shall use images from camera to calculate the cost due for parking based on time between the entry and exit of the vehicle from the parking lot 
| Test Step | Results |
| ------------- | ------------- |
| Approach System Entry with Vehicle registered and owner account is not too much overdue, observe that the gate opens. ||
| After a while, observe the gate closes. (we don't actually drive pass it since there is not enough space) ||
| Repeat the above two steps for parking out. Observe that the GUI this time should indicate you parked out this time. ||
| Observe that a charge is added to the account the vehicle is registered with. Confirm that the time matches the charge applied to account. ||

## The system should include a small display to provide information to users. 
| Test Step | Results |
| ------------- | ------------- |
| the GUI should display the current parking fee_per_hour, max_overdue for the parking lot it belongs ||
| during parking in and parking out, it should provide feedbacks to user ||


## The system shall use a web application as a user interface (UI) for user interaction 
| Test Step | Results |
| ------------- | ------------- |
| Does the system have a web application? ||

## The UI shall allow users to keep track of the time they have spent in a parking lot 
| Test Step | Results |
| ------------- | ------------- |
| Approach system entry with vehicle and enter when the gate opens. ||
| Observe the time in parking lot on the web application. ||

## The UI shall allow users to keep track of which parking lot they have a vehicle currently parked in 
| Test Step | Results |
| ------------- | ------------- |
| Approach system entry with vehicle and enter when the gate opens. ||
| Observe that the location field in the web application has been populated with your vehicle. ||

## The UI shall allow users to securely pay parking expenses. 
| Test Step | Results |
| ------------- | ------------- |
| Follow prompts to pay bill on the web application, observe that payment is made. ||

## The system shall not require any additional infrastructure for power. It shall operate with a battery, or a standard outlet. 
| Test Step | Results |
| ------------- | ------------- |
| System does not use any power source other than standard outlets. ||

## The system shall use facial recognition software to avoid sending personal pictures of pedestrians anywhere for privacy. 
| Test Step | Results |
| ------------- | ------------- |
| Turn on logging in the hardware system. ||
| Approach the system without a vehicle, note that an image is taken, but that an alert is posted denoting that a pedestrian is in the field of the camera. Observe the gate does not open. ||
| Approach the system with a vehicle, observe the gate opening. ||

## The system shall be functional at night. We may or may not need a light source for it since cars have lights for their plates.  
| Test Step | Results |
| ------------- | ------------- |
| Approach the system after sundown. Observe the gate opens as normal. ||

## The user should be able to view his/her parking history 
| Test Step | Results |
| ------------- | ------------- |
| Does web application have a user history view? ||

## The system shall notify admin whenever the onsite system disconnects from the server 
| Test Step | Results |
| ------------- | ------------- |
| Disconnect Camera from System, observe admin notification ||
| Disconnect motion sensor from system, observe admin notification ||
| Disconnect raspberry pi from power, observe admin notification ||

## The system should display warning and block users from entering when the user is not valid
| Test Step | Results |
| ------------- | ------------- |
| Remove license plate from test vehicle. Approach the system with the vehicle. Observe the display posts a notification that the system cannot recognize the vehicle. ||
| Make the parking lot allow less overdue than the test account. Approach the system with the vehicle. Observe the display posts a notification that the system cannot recognize the vehicle. ||

## The system shall function within 10 seconds
| Test Step | Results |
| ------------- | ------------- |
| Approach the system with a valid vehicle. Start a stopwatch when the vehicle is within range of the system. Stop the stopwatch when the gate opens. ||
| Repeat step 1 10 times, observe the average time is less than 10 seconds. ||