# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:
<img width="1052" height="1280" alt="image" src="https://github.com/user-attachments/assets/26f721e5-75ab-4fa4-af9f-131238298b4f" />
<img width="1929" height="1521" alt="image" src="https://github.com/user-attachments/assets/3b67f4d4-f8e0-4389-a1b8-800c680bf6a5" />

# OUTPUT GRAPH:
<img width="758" height="1280" alt="image" src="https://github.com/user-attachments/assets/31a0949b-a963-46c3-9233-dfca9aae4a66" />

# Result :
<img width="1280" height="387" alt="image" src="https://github.com/user-attachments/assets/ca255e4d-6417-4f5e-b469-aad9e23f831d" />

Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



