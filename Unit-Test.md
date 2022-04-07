# Hardware Unit Tests:
## Set Up
Connect the motor, Pi camera, Motion Sensor to Pi.
Connect Pi to power, Wifi, and external monitor. 
Turn on the power.


## ParkIn.py 
<table>
  <tr>
    <th>Test Step</th>
    <th>Expect</th>
    <th>Result</th>
  </tr>
</table>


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

## parkIn.py to add
<table>
  <tr>
    <th>Test Step</th>
    <th>Expected</th>
    <th>Result</th>
  </tr>
  <tr>
    <td width="400"></td>
    <td width="500"></td>
    <td width="400"></td>
  </tr>
</table>

## Main.py. This part contains camera, motion sensor, and GUI tests.
<table>
  <tr>
    <th>Test Step</th>
    <th>Expect</th>
    <th>Result</th>
  </tr>
  <tr>
    <td width="400">Run main.py from cli: python3 main.py</td>
    <td width="500">A GUI window should pop up and display the parking lot name, fee, and current status of the system. Initially after booting it should display Available/Full if nothing is blocking the motion sensor and no hardware failure.</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">Open cli, put it on top of the GUI so you may see both during the testing</td>
    <td width="500">The cli should display current distance in cm every 2s and print information based on current status.</td>
    <td width="400"></td>
  </tr>
  <tr>
    <td width="400">Place object in front of motion sensor greater than 1 meter</td>
    <td width="500">The GUI should still display Available/Full. The cli should show the distance.</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">Place object within 1 meter of the motion sensor and remain stationary within 1 meter</td>
    <td width="500">The GUI should display Please Wait. A picture should be taken and saved on the desktop called "obj.jpg"</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">If that object is a car and the plate can be recognized by the ML module</td>
    <td width="500">The status bar on the GUI should display: Parking + platenumber for 2s.</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">If that object is a car and the plate can be recognized by the ML module</td>
    <td width="500">The status bar on the GUI should display: Parking + platenumber for 2s.</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">If the user is qualified/parking lot not full</td>
    <td width="500">The status bar on the GUI should display: Success for 2s.</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">If the user is not qualified/parking lot full</td>
    <td width="500">The status bar on the GUI should display Failure Info</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">If the user is qualified/parking lot not full continue</td>
    <td width="500">The gate should open and the status bar on the GUI should display: Drive Through for 8s</td>
    <td width="400">To be Done</td>
  </tr>
  <tr>
    <td width="400">If the user is qualified/parking lot not full continue2</td>
    <td width="500">The gate then closes and GUI should display: Please wait for your turn</td>
    <td width="400">To be Done</td>
  </tr>
</table>