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
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 24 AM (2)" src="https://github.com/user-attachments/assets/c8057aaf-d49c-436a-82cb-6d574586e4a1" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 24 AM (3)" src="https://github.com/user-attachments/assets/9b846ce3-533d-4d66-9390-988a5e318b8a" />

# OUTPUT GRAPH :
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 25 AM" src="https://github.com/user-attachments/assets/8764ac36-8724-49e6-bf45-e7976024f02e" />

# RESULT :
The FIR filter was designed using Hanning window.
