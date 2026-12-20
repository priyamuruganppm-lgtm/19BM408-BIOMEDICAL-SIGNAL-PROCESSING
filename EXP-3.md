# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:
<img width="1568" height="1600" alt="image" src="https://github.com/user-attachments/assets/79fa9cf3-15e1-4125-934a-6be1b97e48a3" />
<img width="1278" height="1600" alt="image" src="https://github.com/user-attachments/assets/671cd9ae-94d2-4efd-94f9-2e1c7adfe196" />

# OUTPUT GRAPH :
<img width="803" height="1280" alt="image" src="https://github.com/user-attachments/assets/94949853-a331-4ef4-a2f5-092f467debf9" />

# RESULT:
<img width="1600" height="574" alt="image" src="https://github.com/user-attachments/assets/cedd4626-b064-4805-893c-037b0bdbe070" />

Thus, the Fast Fourier Transform of the given discrete-time signal was successfully computed using the Radix-2 Decimation-in-Time (DIT) FFT algorithm in MATLAB.


