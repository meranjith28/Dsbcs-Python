# Dsbcs-Python
AIM:

To write a program to perform DSBSC modulation and demodulation using PYTHON and study its spectral characteristics

EQUIPMENTS REQUIRED

1.	Software: Python with NumPy and Matplotlib libraries
2.	Hardware: Personal Computer

Algorithm:

1.	Define Parameters:
•	Fs: Sampling frequency.
•	T: Duration of the signal.
•	Fc: Carrier frequency.
•	Fm: Frequency of the message signal.
•	Amplitude: Maximum amplitude of the message signal.
2.	Generate Signals:
•	Message Signal: A sinusoidal signal that will be modulated.
•	Carrier Signal: A high-frequency sinusoidal signal used for modulation.
3.	DSBSC Modulation:
•	Modulated Signal: Multiply the message signal by the carrier signal to produce the DSBSC signal.
4.	DSBSC Demodulation:
•	Multiplication: Multiply the modulated signal by the carrier signal to get the product of the message signal with itself (i.e., the original message signal plus high-frequency components).
•	Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high- frequency components and recover the original message signal.
5.	Visualization:
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal after demodulation.
PROCEDURE

•	Refer Algorithms and write code for the experiment.
•	Open PYTHON COLLAB
•	Type your code in New Editor
•	Save the file
 
•	Execute the code
•	If any Error, correct it in code and execute again
•	Verify the generated waveform using Tabulation and Model Waveform

Program
```
import numpy as np
import matplotlib.pyplot as plt

# Parameters
Am = 4.7      # Message amplitude
Ac = 9.4      # Carrier amplitude
fm = 376      # Message frequency (Hz)
fc = 3760     # Carrier frequency (Hz)
fs = 376000   # Sampling frequency (Hz)

# Time vector
t = np.arange(0, 2/fm, 1/fs)

# Message signal
m = Am * np.cos(2 * np.pi * fm * t)
plt.subplot(3, 1, 1)
plt.plot(t, m)
plt.title("Message Signal")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")

# Carrier signal
c = Ac * np.cos(2 * np.pi * fc * t)
plt.subplot(3, 1, 2)
plt.plot(t, c)
plt.title("Carrier Signal")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")

# DSB-SC Modulated Signal
s = m * c
plt.subplot(3, 1, 3)
plt.plot(t, s)
plt.title("DSB-SC Modulated Signal")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")

# Layout and show
plt.tight_layout()
plt.show()
```
Output Graph:

![WhatsApp Image 2025-11-28 at 19 55 30_3ea3edb8](https://github.com/user-attachments/assets/a3072afe-211f-4ae9-8c2c-22614900d1e2)

Tablular Column:

![WhatsApp Image 2025-11-28 at 19 56 49_38b45a18](https://github.com/user-attachments/assets/53fed390-62a4-4035-8250-fb39b37c20be)


Result

Thus the DSB-SC-AM Modulation and Demodulation is generated.
