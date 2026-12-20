# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1414" height="1600" alt="image" src="https://github.com/user-attachments/assets/ff06cef2-1489-4b47-b34a-471e9fc7b079" />
<img width="1201" height="1600" alt="image" src="https://github.com/user-attachments/assets/fa943207-5ff4-4a5b-ae4f-f5830fee8a65" />

# OUTPUT GRAPH :
<img width="1600" height="1185" alt="image" src="https://github.com/user-attachments/assets/be170e62-ea47-4f94-8d76-676de114c177" />

# RESULT :
<img width="1600" height="563" alt="image" src="https://github.com/user-attachments/assets/c49d9987-fe0d-46dc-a8e8-b277f6ef8268" />

The FIR filter was designed using Hamming window .

