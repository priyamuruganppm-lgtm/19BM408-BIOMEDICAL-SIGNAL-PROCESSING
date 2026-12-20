# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="1280" height="623" alt="image" src="https://github.com/user-attachments/assets/4d76a681-2109-43b2-be34-d26e413bb5d8" />
<img width="746" height="1280" alt="image" src="https://github.com/user-attachments/assets/91829e92-3b1b-4425-bcfd-8445186f6037" />
<img width="1600" height="619" alt="image" src="https://github.com/user-attachments/assets/8db2aabe-2cdf-4a52-81c3-adc3b97af668" />

# OUTPUT GRAPH :
<img width="2179" height="2304" alt="image" src="https://github.com/user-attachments/assets/1fbfcd73-3068-42c1-a271-c9e1cd6b87ef" />

# RESULT :
<img width="1869" height="1967" alt="image" src="https://github.com/user-attachments/assets/618cd318-833c-42f4-a2e0-7b3c7fce6748" />

Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Frequency (DIF) FFT algorithm in MATLAB.

