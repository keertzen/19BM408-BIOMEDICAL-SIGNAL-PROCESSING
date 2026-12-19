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
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 23 AM (2)" src="https://github.com/user-attachments/assets/5719cb66-de76-4d2a-acb9-cf9973abc1d3" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 24 AM" src="https://github.com/user-attachments/assets/dbbe2a67-0abe-4b10-b875-290c4e8049f2" />

# OUTPUT GRAPH :
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 24 AM (1)" src="https://github.com/user-attachments/assets/2a6b6e3d-6751-4816-a3d4-c5cd1309e6dd" />

# RESULT :
The FIR filter was designed using Hamming window .
