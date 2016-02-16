Welcome to the betaBot2016 wiki!

# Getting the code
* If you are on Windows, please execute: git config --global core.autocrlf false
* If you are on Mac, please make sure your line endings in Eclipse are set to CRLF
* When cloning this, be sure to name your local folder 'BetaBot' not betaBot2016
* You will need to add the NetworkTables.jar and WPILib.jar to the Project properties / Java Build Path / Libraries

# Tasks
* Update the image processing PID to incorporate the Gyro
* Update the image processing to the latest version of GRIP
* Tune the image processing turn PID
* Test the LIDAR drive to distance
* Image Process Fallback Procedure
  + Axis camera connected to the robot
  + Add IP cam to SmartDashboard to verify that you can connect to the Axis camera from a PC on the robot network
  + reconfigure if the above step doesn't work - use the AXIS config utility or reset the cam and use the camera's web page
  + run GRIP on driver station or on another PC for testing purposes
  + replace the current webcam input with an IP cam input and set for the AXIS camera
  + Run the GRIP pipeline on the computer and verify that the outputs are being generated.
