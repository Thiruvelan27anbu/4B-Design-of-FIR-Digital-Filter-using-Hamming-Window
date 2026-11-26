# FIR-FILTER-DESIGN
# EXP 4 b: Design-of-FIR-Digital-Filter-using-Hamming-Window

# AIM 1:  To perform Design-of-LOWPASS FIR-Digital-Filter-using-Hamming-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc; clear; close;

N = 21;
wc = %pi / 2;
alpha = (N - 1) / 2;

hd = zeros(1, N); for n = 0 : N-1 if n == alpha then hd(n+1) = wc / %pi; else hd(n+1) = sin(wc * (n - alpha)) / (%pi * (n - alpha)); end end

w = zeros(1, N); for n = 0 : N-1 w(n+1) = 0.54 - 0.46 * cos((2 * %pi * n) / (N - 1)); end

h = hd .* w;

[H, w_freq] = frmag(h, 256);

figure; subplot(2, 1, 1); plot2d3(0:N-1, h);
plot(0:N-1, h, 'ro');
xtitle('Impulse Response', 'n', 'h(n)'); xgrid(1);

subplot(2, 1, 2); H_dB = 20 * log10(H);
plot(w_freq, H_dB); xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)'); xgrid(1);

# OUTPUT: 

<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/7d1abe81-b340-4f42-ae6b-efba56360f2e" />

# RESULT: 

Thus design of low pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 2: To perform DESIGN OF HIGH PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clear; close;

N = 21;
wc = %pi / 2;
alpha = (N - 1) / 2;

hd = zeros(1, N); for n = 0 : N-1 if n == alpha then hd(n+1) = 1 - (wc / %pi); else hd(n+1) = -sin(wc * (n - alpha)) / (%pi * (n - alpha)); end end

w = zeros(1, N); for n = 0 : N-1 w(n+1) = 0.54 - 0.46 * cos((2 * %pi * n) / (N - 1)); end

h = hd .* w;

[H, w_freq] = frmag(h, 256);

figure; subplot(2, 1, 1); plot2d3(0:N-1, h);
plot(0:N-1, h, 'ro');
xtitle('Impulse Response', 'n', 'h(n)'); xgrid(1);

subplot(2, 1, 2); H_dB = 20 * log10(H);
plot(w_freq, H_dB); xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)'); xgrid(1);
# OUTPUT: 
<img width="1917" height="897" alt="image" src="https://github.com/user-attachments/assets/753d44af-df1f-46e5-838c-18c713f91527" />


# RESULT: 
Thus design of HIGH pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 3: To perform DESIGN OF BAND PASS FIR DIGITAL FILTERS using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc; clear; close;

N = 21;
wc1 = %pi / 4;
wc2 = 3 * %pi / 4;
alpha = (N - 1) / 2;

hd = zeros(1, N); for n = 0 : N-1 if n == alpha then hd(n+1) = (wc2 - wc1) / %pi; else hd(n+1) = (sin(wc2 * (n - alpha)) - sin(wc1 * (n - alpha))) / (%pi * (n - alpha)); end end

w = zeros(1, N); for n = 0 : N-1 w(n+1) = 0.54 - 0.46 * cos((2 * %pi * n) / (N - 1)); end

h = hd .* w;

[H, w_freq] = frmag(h, 256);

figure; subplot(2, 1, 1); plot2d3(0:N-1, h);
plot(0:N-1, h, 'ro');
xtitle('Impulse Response', 'n', 'h(n)'); xgrid(1);

subplot(2, 1, 2); H_dB = 20 * log10(H);
plot(w_freq, H_dB); xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)'); xgrid(1);

# OUTPUT: 
<img width="1917" height="893" alt="image" src="https://github.com/user-attachments/assets/d1f8ee55-5326-452b-97a2-aa5d04d9a649" />


# RESULT: 
Thus design of BAND pass FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.

# AIM 4: To perform DESIGN OF BAND STOP FIR DIGITAL FILTER using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc; clear; close;

N = 21;
wc1 = %pi / 4;
wc2 = 3 * %pi / 4;
alpha = (N - 1) / 2;

hd = zeros(1, N); for n = 0 : N-1 if n == alpha then hd(n+1) = 1 - ((wc2 - wc1) / %pi); else hd(n+1) = (sin(wc1 * (n - alpha)) - sin(wc2 * (n - alpha))) / (%pi * (n - alpha)); end end

w = zeros(1, N); for n = 0 : N-1 w(n+1) = 0.54 - 0.46 * cos((2 * %pi * n) / (N - 1)); end

h = hd .* w;


[H, w_freq] = frmag(h, 256);

figure; subplot(2, 1, 1); plot2d3(0:N-1, h);
plot(0:N-1, h, 'ro');
xtitle('Impulse Response', 'n', 'h(n)'); xgrid(1);

subplot(2, 1, 2); H_dB = 20 * log10(H);
plot(w_freq, H_dB); xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)'); xgrid(1);

# OUTPUT: 
<img width="1917" height="891" alt="image" src="https://github.com/user-attachments/assets/557a21ec-e694-409d-a2fb-edc5ee45aecc" />

# RESULT 
Thus design of BAND STOP FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.



# RESULT: 
Thus design of BAND STOP FIR digital filter using-Hamming-Window waveforms were plotted and output was verified.
