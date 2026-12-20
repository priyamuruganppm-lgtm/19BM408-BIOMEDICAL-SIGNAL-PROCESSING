# DESIGN OF DIGITAL CHEBYSHEV LOW PASS FILTER USING BILINEAR TRANSFORMATION

# AIM:
To design a digital Chebyshev low pass filter using the bilinear transformation method in MATLAB satisfying the following constraints:

0.8≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.2;0.32π≤ω≤π
Assume sampling period T=1second.

# APPARATUS REQUIRED :

MATLAB software
  
Computer system
  
Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.32π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.8)≈1.94" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.2)≈13.98" dB"

Sampling period:

T=1" second"

# Theory:

Chebyshev filters provide a sharper transition between passband and stopband compared to Butterworth filters but allow ripples in the passband (Type-I).
The bilinear transformation converts an analog filter into a digital filter using:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is required to compensate for frequency warping introduced by bilinear transformation.
Steps involved:
Prewarp the digital frequencies.
Design an analog Chebyshev filter.
Convert it into a digital filter using bilinear transformation.
Plot magnitude and phase response.

# ALGORITHM :

1)Specify passband and stopband edge frequencies.

2)Convert digital frequencies into analog frequencies using pre-warping.

3)Calculate filter order using Chebyshev approximation.

4)Design analog Chebyshev low pass filter.

5)Convert analog filter to digital filter using bilinear transformation.

6)Plot frequency response using freqz.

7)Verify that the designed filter meets the given constraints.

# MATLAB CODE :
<img width="1280" height="476" alt="image" src="https://github.com/user-attachments/assets/20033923-38c4-4318-8546-d3915f0f5da9" />
<img width="822" height="1280" alt="image" src="https://github.com/user-attachments/assets/8d22df7d-9551-4ec6-93f9-990c52db762d" />
<img width="1808" height="1782" alt="image" src="https://github.com/user-attachments/assets/99decf5f-3ec2-4cdd-90b9-3edc9d8bb706" />

# OUTPUT GRAPH :
<img width="2048" height="1816" alt="image" src="https://github.com/user-attachments/assets/6f77d1eb-a5e4-4a92-856c-2416bb7c169b" />

# RESULT:
<img width="1600" height="562" alt="image" src="https://github.com/user-attachments/assets/1bd6b83f-8110-4e6b-8574-eda8be40eb59" />

A digital Chebyshev low pass filter satisfying the given specifications was successfully designed using the bilinear transformation method and its frequency response was verified using MATLAB.
