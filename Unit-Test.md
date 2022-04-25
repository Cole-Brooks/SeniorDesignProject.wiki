# Hardware Unit Tests:
## Set Up
Connect Pi camera, Motion Sensor to Pi.
Connect Pi to power, Wifi, and external monitor/or use vnc viewer. 
Turn on the power.
Use the test database.
Note: by blocking both R and T on the motion sensor, it should behave as nothing within range as it will time out (https://lastminuteengineers.com/arduino-sr04-ultrasonic-sensor-tutorial/)

Set up a testing parking lot and a testing user account in the database (through Web interface)
Ex: parkinglot: Hongyu Private, 411 E Market S.t., free_spots 3, max_overdue 50
Ex: car: LMW737, owner is testUserCB


Update 04/17/2022, unit test for all but parkIn.py passed, there were two columns need default value/nullable.
Update: modified pgplsql function for inserting default value. all unit tests passed.
## sendAlert.py
<table>
  <tr>
    <th>Test Step</th>
    <th>Expect</th>
    <th>Result</th>
  </tr>
  <tr>
    <td width="400">Run sendAlert.py from cli: python3 sendAlert.py</td>
    <td width="500">The script should send text message to the phone given in the script</td>
    <td width="400">Same as Expected</td>
  </tr>
</table>

## readPlate.py
<table>
  <tr>
    <th>Test Step</th>
    <th>Expected</th>
    <th>Result</th>
  </tr>
  <tr>
    <td width="400">Run readPlate.py from cli: python3 readPlate.py -p xxx.jpg</td>
    <td width="500">If the xxx.jpg is clear enough and contains a valid US car plate number, 
       it should print out the license plate number with confidence from 0 to 1; Otherwise print no plate found</td>
    <td width="400">('LMW737', '93.2713')</td>
  </tr>
</table>

## parkIn.py
<table>
  <tr>
    <th>Test Step</th>
    <th>Expected</th>
    <th>Result</th>
  </tr>
  <tr>
    <td width="400">run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">print current fee_per_hour, free_spots, max_overdue, admin_phone_num. Then parkIn</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">check database for car info, parking lot info</td>
    <td width="500">DB should have car info updated, parking lot free spots updated</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">wait for some time (ex: 1 min), run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">print current fee_per_hour, free_spots, max_overdue, admin_phone_num. Then parkOut</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">check database for car info, parking lot info, parking-history, user balance</td>
    <td width="500">the DB should contains a new entry for history, parking lot freespots return to before, car info updated; user balance should update</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">change the platenumber into unregistered one, comment out except parkIn logic in the __main__; run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">should display message rejecting the parkin due to not registered</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">change the maxOverdue to a value lower than the customer's balance, comment out except parkIn logic in the __main__; run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">should display message rejecting the parkin due to overdue</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">restore max_overdue to a higher value; change the freespots to 0, comment out except parkIn logic in the __main__; run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">should display message rejecting the parkin due to Full</td>
    <td width="400">Same as Expected</td>
  </tr>
</table>

## Main.py and wakingUP.py. This part contains camera, motion sensor, and GUI tests. Remember to comment out the line for auto-deleting image.
<table>
  <tr>
    <th>Test Step</th>
    <th>Expect</th>
    <th>Result</th>
  </tr>
  <tr>
    <td width="400">Run main.py from cli: python3 main.py</td>
    <td width="500">A GUI window should pop up and display the parking lot allowed max-overdue, fee per hour, and current status of the system. Initially after booting it should display Available/Full if nothing is blocking the motion sensor and no hardware failure.</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">Open cli, put it on top of the GUI so you may see both during the testing</td>
    <td width="500">The cli should display current distance in cm every 2s and print information based on current status.</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">Place object in front of motion sensor greater than 1 meter</td>
    <td width="500">The GUI should display come closer. The cli should show the distance.</td>
    <td width="400">Same as Expected</td>
  </tr>
  <tr>
    <td width="400">Place object within 1 meter of the motion sensor and remain stationary within 1 meter</td>
    <td width="500">The GUI should display Please Wait. A picture should be taken and saved on the desktop called "obj.jpg"</td>
    <td width="400">Same as Expected</td>
  </tr>
</table>