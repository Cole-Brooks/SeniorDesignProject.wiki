# Hardware Unit Tests:
## Set Up
Connect Pi camera, Motion Sensor to Pi.
Connect Pi to power, Wifi, and external monitor/or use vnc viewer. 
Turn on the power.
Use the test database.
Note that you may block one side of the motion sensor to simulate nothing within range

Set up a testing parking lot and a testing user account in the database (through Web interface)
Ex: parkinglot: Hongyu's Private, 411 E Market S.t., free_spots 3, max_overdue 50
Ex: car: LMW737, owner is testUserCB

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
    <td width="400">To be Done</td>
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
    <td width="400">To be Done</td>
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
    <td width="500">print current fee_per_hour, free_spots, max_overdue, admin_phone_num. Then parkIn, wait 1min, parkout</td>
    <td width="400">todo</td>
  </tr>
  <tr>
    <td width="400">change the platenumber into unregistered one, comment out except parkIn logic in the __main__; run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">should display message rejecting the parkin due to not registered</td>
    <td width="400">todo</td>
  </tr>
  <tr>
    <td width="400">change the maxOverdue to a value lower than the customer's balance, comment out except parkIn logic in the __main__; run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">should display message rejecting the parkin due to overdue</td>
    <td width="400">todo</td>
  </tr>
  <tr>
    <td width="400">change the freespots to 0, comment out except parkIn logic in the __main__; run parkIn.py from cli: python3 parkIn.py</td>
    <td width="500">should display message rejecting the parkin due to Full</td>
    <td width="400">todo</td>
  </tr>
  <tr>
    <td width="400">continue from last step</td>
    <td width="500">The GUI should also show Full as status when nothing is within range and no hardware failure</td>
    <td width="400">todo</td>
  </tr>
</table>

## Main.py. This part contains camera, motion sensor, and GUI tests. Remember to comment out the line for auto-deleting image.
<table>
  <tr>
    <th>Test Step</th>
    <th>Expect</th>
    <th>Result</th>
  </tr>
  <tr>
    <td width="400">Run main.py from cli: python3 main.py</td>
    <td width="500">A GUI window should pop up and display the parking lot allowed max-overdue, fee per hour, and current status of the system. Initially after booting it should display Available/Full if nothing is blocking the motion sensor and no hardware failure.</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">Open cli, put it on top of the GUI so you may see both during the testing</td>
    <td width="500">The cli should display current distance in cm every 2s and print information based on current status.</td>
    <td width="400"></td>
  </tr>
  <tr>
    <td width="400">Place object in front of motion sensor greater than 1 meter</td>
    <td width="500">The GUI should display come closer. The cli should show the distance.</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">Place object within 1 meter of the motion sensor and remain stationary within 1 meter</td>
    <td width="500">The GUI should display Please Wait. A picture should be taken and saved on the desktop called "obj.jpg"</td>
    <td width="400">To be Done</td>
  </tr>
</table>