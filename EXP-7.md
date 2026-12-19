# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="729" height="1133" alt="WhatsApp Image 2026-12-19 at 10 45 22 AM" src="https://github.com/user-attachments/assets/7571b57a-11a4-44cc-9157-6a40e3fbe6c2" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 23 AM" src="https://github.com/user-attachments/assets/886df8aa-ac65-4a45-8734-b138ed7e2e8b" />

# OUTPUT GRAPH :
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-19 at 10 45 23 AM (1)" src="https://github.com/user-attachments/assets/bb981e6d-c2b7-4cb5-8d02-b1761a8730b3" />

# RESULT :
The FIR filter was designed using Rectangular window.
