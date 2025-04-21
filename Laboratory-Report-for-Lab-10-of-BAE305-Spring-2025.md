# Laboratory Report for Lab 10 of BAE305 Spring 2025
# Lab 10 - Python and AI: Surrender Your Data to Our Future AI Helpers 
* By: Mia Larned and Cooper Correa 
* April 23,2025


# Summary
The purpose of Lab 10 

# Materials
One Computer with access to Streamlit, a Python Compiler, and GitHub 

# Assembly Procedures

1) The robot/car circuit remains assembled from the last lab, and Arduino IDE is opened and PID_v2 Library is installed.

1.1 In Arduino IDE, Library Manager is opened and PID_v2 is downloaded. 

2) The robot sketch used in the previous labs is opened and modified.

2.1 The PID_v2 library is included in the code using "#include <PID_V2.h>".

2.2 The setpoint, measurement, output, Kp, Ki, and Kd variables are defined as type double. 

2.3 The PID distance is created by using the line "PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);" before the setup function.

2.4 The PID is initialized by including the lines "myPID.SetTunings(Kp, Ki, Kd);
myPID.SetMode(AUTOMATIC);" in the setup function.

2.5 The PID is run by including the line "myPID.Compute();" after the distance is obtained within the loop function. 

2.6 The setpoint, measurement, and output values are coded to written in the serial port.

2.7 The code is verified through testing and resolving errors if any.

3) A function is written to tell the robot to move back or forward depending on the measured distance from an object found by the ultrasonic sensor. 

3.1 The map function "map(variable, minValue, maxValue, newminValue, newmaxValue)" is utilized to assign the speed of the motors a value between -255 to 255. 

3.2 A line utilizing the sum of the setpoint minus the measured distance is used to inform the robot if it is required to advance or reverse.

3.3 The code is tuned to not run into the object being measured for distance or too far from said object by adjusting the Kp, Ki, and Kd values.

# Test Results
1. In Part 1 of our lab, we were responsible for generating a Python function that accessed the water quality database, "station.csv," filtered for unique site names, and displayed their location information without duplication. We then created a map that visualized the location of each station in the database.



2. In Part 2 of our lab, we were tasked with generating a Python function that accessed the database, "narrowresult.csv," filtered for a specific water quality characteristic, and plotted the data over time. Each monitoring site was to be represented as a separate line with a distinct color. We then had to modify the code to allow for the selection and visualization of two characteristics simultaneously.

3. In Part 3 of our lab, we needed to develop a Streamlit web application that allowed users to upload the two water quality databases from Parts 1 and 2, search for a specific contaminant, and filter the data by value ranges and timeframes. The app also needed to update a map to display only the stations where the contaminant was detected within the selected criteria and also generated a trend plot over time for the contaminant at those locations. We set up the Streamlit environment via GitHub, deployed the app on Streamlit Community Cloud, and included a requirements.txt file to manage necessary Python libraries.

# Discussion



# Conclusion

