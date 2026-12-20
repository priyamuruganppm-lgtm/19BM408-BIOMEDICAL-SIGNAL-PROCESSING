# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="2289" height="1582" alt="image" src="https://github.com/user-attachments/assets/b5229f09-8cdb-46e9-9045-002eff47b6ae" />
<img width="784" height="1280" alt="image" src="https://github.com/user-attachments/assets/a7640e44-002b-4511-87f2-ab04806fb198" />
<img width="1637" height="754" alt="image" src="https://github.com/user-attachments/assets/3c1e4f72-2436-4170-ad6e-e4c0a256a9d9" />

# OUTPUT GRAPH :
<img width="2089" height="1477" alt="image" src="https://github.com/user-attachments/assets/1614e9f5-4fb4-49a8-a308-5546699e365c" />

# RESULT :
<img width="1600" height="771" alt="image" src="https://github.com/user-attachments/assets/7545db90-554c-4ccc-85af-01a0eb0a6f29" />

The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

