# EXPT-3-SSB-SC-AM-MODULATOR-AND-DEMODULATOR
Simulation of SSB-SC AM modulator and demodulator using SCILAB. Demonstrates the generation of a Single Sideband Suppressed Carrier signal by selecting one sideband and recovering the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
SSB-SC-AM MODULATOR AND DEMODULATOR  
To write a program to perform SSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: The baseband signal that will be modulated. 
 Carrier Signal: A high-frequency signal used for modulation. 
 Analytic Signal: Constructed using the Hilbert transform to get the in-phase and 
quadrature components. 
3. SSBSC Modulation: 
 Modulated Signal: Create the SSBSC signal using the in-phase and quadrature 
components, modulated by the carrier. 
4. SSBSC Demodulation: 
 Mixing: Multiply the SSBSC signal with the carrier to retrieve the message signal. 
 Low-pass Filtering: Apply a low-pass filter to remove high-frequency components 
and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, SSBSC modulated signal, and the recovered signal after 
demodulation. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION 
<img width="864" height="1600" alt="image" src="https://github.com/user-attachments/assets/87dc93bc-4765-4db0-8e89-8fd15d0bf61e" />



# CALCULATION 
<img width="879" height="1600" alt="image" src="https://github.com/user-attachments/assets/4ef0f925-02ca-4a58-abed-d709f7ae63ab" />
<img width="937" height="1599" alt="image" src="https://github.com/user-attachments/assets/3dcdf160-77ba-43d2-88db-6f3e5f0fc765" />




# MODEL GRAPH 
<img width="848" height="1600" alt="image" src="https://github.com/user-attachments/assets/6fb555e6-57cf-4c7a-9f4a-e541ef092c87" />



# RESULT
