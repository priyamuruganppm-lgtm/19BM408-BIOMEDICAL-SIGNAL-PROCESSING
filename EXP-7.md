# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1280" height="791" alt="image" src="https://github.com/user-attachments/assets/4042eca5-fb0f-41d6-8012-ec84a3d860ac" />
<img width="805" height="1280" alt="image" src="https://github.com/user-attachments/assets/cb1b4dde-6e56-4546-a3ed-e7e71582cd42" />

# OUTPUT GRAPH :
<img width="1501" height="1196" alt="image" src="https://github.com/user-attachments/assets/600e218a-7293-4722-b546-a031e6580cc1" />

# RESULT :
<img width="1280" height="565" alt="image" src="https://github.com/user-attachments/assets/3382f705-349d-4d2d-941a-caab7186a4f8" />

The FIR filter was designed using Rectangular window.
