# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="1880" height="2074" alt="WhatsApp Image 2026-12-20 at 12 48 47 PM" src="https://github.com/user-attachments/assets/3f623bbb-6624-40d0-acb8-98a9fdd32f03" />
<img width="1576" height="1600" alt="image" src="https://github.com/user-attachments/assets/66323cfc-1d6b-47d4-8149-0bf0c1ccc8a7" />

# OUTPUT GRAPH :
<img width="791" height="1280" alt="image" src="https://github.com/user-attachments/assets/84eb52b6-e11a-444d-8f89-f6053dbe9ef0" />

# Result :
<img width="1600" height="540" alt="image" src="https://github.com/user-attachments/assets/eed07e65-87d0-450e-9831-c8fe844e5c58" />

Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



