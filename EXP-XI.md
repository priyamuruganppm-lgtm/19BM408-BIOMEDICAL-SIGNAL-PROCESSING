# Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :
<img width="1973" height="2425" alt="image" src="https://github.com/user-attachments/assets/e4bc6579-ac25-4361-9784-8f9bd3d346d8" />
<img width="1725" height="712" alt="image" src="https://github.com/user-attachments/assets/cd75d88e-c58c-4a66-bc43-6d4aaa49675b" />

# OUTPUT GRAPH :
<img width="1980" height="1662" alt="image" src="https://github.com/user-attachments/assets/b4a6daee-f9fc-422b-a6d8-461b229289ca" />

# RESULT :
<img width="1600" height="909" alt="image" src="https://github.com/user-attachments/assets/4987aaca-a349-47b1-8779-3027cdada72f" />

The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.

