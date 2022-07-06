
### Here are the following steps required to get rid of the Teach Pendant from the Universal Robots arms.


### On the Robot

On the UR's startup software, navigate to the Installation tab and then to safety. Under safety, go to Hardware.

Type in your password to unlock the options. 

Make sure under TeachPendant, "No" is selected and None for "Injection molding machine interface" or for any other options that could appear.

Make sure to apply the changes!

***Important!***

This is a common issue that others have faced but make sure to save the installation as "default.installation" or you might run into errors when you startup the robot next time.

Check the Remote Control tab under Settings to ensure that remote control is enabled. This allows the user to call the services that can power on, power off, etc the robot from your computer. 

Finally, switch from Local to Remote in the top right of the screen. 

You can now remove the pendant~

Last note, make sure to also have the script you intend to run as the default program. This can be done by going to Installation -> Startup. Enable "Load default program" and choose the script. For the two options that appear below the program choice, choose "Di.Input".
## On the command line

From the command line, you can now turn on/off the robot as well as play the external control script on the UR. A walkthrough of this would like this likes
```
rosservice call /ur_hardware_interface/dashboard/power_on 

rosservice call /ur_hardware_interface/dashboard/brake_release 

rosservice call /ur_hardware_interface/dashboard/play 
```
The commands above turn on the robot, releases the brakes and then plays the last script played on the system. Note, brake release also powers on the robot but for clarity power_on was included.