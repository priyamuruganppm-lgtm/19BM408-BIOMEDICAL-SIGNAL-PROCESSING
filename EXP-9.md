# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1280" height="743" alt="image" src="https://github.com/user-attachments/assets/3e425571-ea9c-4108-868d-b1b9104854b7" />
<img width="800" height="1280" alt="image" src="https://github.com/user-attachments/assets/b1dac9e2-1b4a-46d7-b030-eef739550fe8" />
<img width="1872" height="1534" alt="image" src="https://github.com/user-attachments/assets/c4c5b52f-36a1-483e-8810-2a7c1a2355da" />

# OUTPUT GRAPH :
<img width="2239" height="1618" alt="image" src="https://github.com/user-attachments/assets/1de872ce-fa37-481a-b13c-c87a5858462d" />

# RESULT :
<img width="1600" height="897" alt="image" src="https://github.com/user-attachments/assets/6b844ec4-7aa2-4f47-aef2-fe4f46c5539b" />

The FIR filter was designed using Hanning window.
