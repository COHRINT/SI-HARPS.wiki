Welcome to the SI-HARPS wiki!

Steps to run HARPS:
1. Start Unreal: Click on the top of the three 120GB disks, click on WindowsNoEditor, right-click on HARPS.exe, click on open-with - Wine...

2. Open Terminal: (Ctrl+Alt+Delete)

3. Start Roscore: roscore

4. Create a new tab in terminal: (Ctrl+Shift+t)

5. Go to SI-HARPS directory: cd catkin_ws/src/SI-HARPS

6. Start interface: rosrun harps_interface designInterface.py

7. Open new tab (same as 4.)

8. Get drone images: python3 ../ros_airsim_bridge/scripts/2droneimages.py

9. Open new tab (same as 4.)

10. Activate drone: python3 ../ros_airsim_bridge/scripts/moveGoals.py 

HINT: If you don't know, when typing in terminal sometimes you only have to spell first part of word and then press Tab, and terminal will fill out the rest if there was only one option that start with those letters. However, sometimes you have to type more before you can "tab complete"

Note: Handling errors:
	* If the computer freezes, you'll just have to restart it for now by pressing power button on the left computer tower.
	
	* If the drone starts going crazy with it's flying (you'll know if it is) there is a stop command: in terminal type:

		rostopic pub /Drone1/Stop std_msgs/Int16 "data: 0" 
		
		If that didn't fix the drone, you will have to restart the project, just close everything except for roscore tab, and restart the 10 steps.
		

HARPS is now running

* To change the image on the interface you can click on the different camera tabs

* To give the drone a goal, for now we have to actually type it into terminal:
rostopic pub /Drone1/Goal harps_interface/path "x:
- 0
y:
- 0"

	HINT: definitely use a lot of "tab complete" for this

	Where you will replace the 0's with the x and y coordinates you wish to go to. 

* Zoom in and out of part of map: Go over part of map you wish to zoom into, and roll the scroll thing on mouse forward.

* Draw and label landmark on map: Draw shape on map while holding down click, and then type name of landmark and click ok

	Note: This landmark will not be an option for push statements ("The Target: " sentence thing)