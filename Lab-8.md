# Goal
The goal of Lab 8 is to learn what is Fourier transform and take Fourier transform of a wave that is the sum of three cosine functions, use it to analyze the number of sunspots vs. time, and analyze the frequencies and harmonic that give different instruments their different tone.

# Overview
We will create a sum sin/cos waves and apply Fourier transform into it 

Analyzing the periodicity in Sunspots with Fourier transform.

Use multiple sin/cos waves to form a square wave.

Analyze the sound of musical instruments with Fourier transform.

# Content
### Cosine function sum
To begin with, we will create three cos functions with different angular frequencies, amplitudes, and phase shifts.  The conditions are: 
    
Create a time array that goes from 0<t<4 with 100 steps

Set the angular frequencies: ω=[π,2π,4π]

Set the amplitudes: A=[0.5,1,0.75]

Set the phase shifts: ϕ=[π/2,π,3π/2]

Then graph the individual curves and the sum of the three cosine functions.

Then the code written down is:
```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# set up the three cosine curves
omega = [np.pi,2*np.pi,4*np.pi]
A = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
cos_1 = A[0]*np.cos(omega[0]*t+phi[0])
cos_2 = A[1]*np.cos(omega[1]*t+phi[1])
cos_3 = A[2]*np.cos(omega[2]*t+phi[2])
sumwave = cos_1+cos_2+cos_3
```
Then we can plot the graphs that will show each wave and the summed wave,
```python
# create your graph here
plt.figure(figsize=(10,5))
plt.subplot(2,1,1)
plt.plot(t,cos_1,label='cos(1)')
plt.plot(t,cos_2,label='cos(2)')
plt.plot(t,cos_3,label='cos(3)')
plt.legend()
plt.subplot(2,1,2)
plt.plot(t,sumwave)
plt.xlabel('time')
plt.ylabel('amplitude')
plt.grid()
```
The plots look like:
![Untitled](https://github.com/user-attachments/assets/29718cc7-bed5-4b2f-9247-63674a5045da)

The second part of this section is to compute the Fourier transform into the summed wave.  We are provided with three different fft functions.  For this part, the code is:
```python
# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(sumwave)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n= len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure(figsize=(10,5))
plt.plot(freq,power)
plt.xlabel('frequency')
plt.ylabel('power')
plt.grid()
```
The resulting graph is:
![Untitled](https://github.com/user-attachments/assets/6a34eb6e-7ba3-4f3c-b053-449cc2b8d03e)

In order to see if we get the correct result, we will use irfft to take the inverse Fourier transform of Y and plot the result.  In theory, the plot should look like the summed wave.  The code is:
```python
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t
plt.figure(figsize=(10,5))
plt.plot(t,Yinv)
plt.xlabel('time')
plt.ylabel('amplitude')
plt.grid()

# overplot sumwave vs t using a dashed line
plt.plot(t,sumwave,'--')
```
The plot looks like this, which is the same as the shape of the summed wave.
![Untitled](https://github.com/user-attachments/assets/deb77b4f-e849-4783-b8ca-88fc3a0f32d5)

### Sunspots
In this part, we will use the Fourier transform to analyze the periodicity in sunspots.  The first step is to read the data file, then we use the data to plot a graph that show the relationship between time and number of sunspots.

The code is:
```python
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
# code to read in file
# save the month as month and the number of sunspots as nspots
month, nspots = np.loadtxt('sunspots.txt',unpack=True)
# make your graph here
plt.figure(figsize=(10,5))
plt.plot(month/12,nspots)
plt.xlabel('month')
plt.ylabel('number of sunspots')
plt.grid()
plt.xlim(0,25)
```
The plot would look like:
![Untitled](https://github.com/user-attachments/assets/49e8c6f7-f10e-4440-a637-a8ad9e9b566a)

In the next part, we will use the rft function to analyze the periodicity of the number of sunspots.  The code is:
```python
# run np.fft.rfft on nspots
np.fft.rfft(nspots)
# copy code from part 2 to convert the output of np.fft.rfft to power
Y = np.fft.rfft(nspots)
power = np.abs(Y)

# calculate the corresponding frequencies using np.fft.rfftfreq
n= len(month)
dt = month[1]-month[0]
freq = np.fft.rfftfreq(n, d = dt)

# calculate the period corresponding to each frequency
period = 1/freq

# plot the power versus period, rather than versus frequency
plt.figure(figsize=(10,5))
plt.plot(period/12,power)
plt.xlabel('period')
plt.ylabel('power')
plt.grid()
plt.xlim(0,20)
```
![Untitled](https://github.com/user-attachments/assets/733dab65-9fba-41ee-932d-9f15f7ac87d0)

By zooming into a certain section of the plot, we can see the plot provided us with the period about 11 years, which is the same as the known value.

### Build square wave from cosine function
Since almost every wave can be resented as a series of sine/cosine functions.  We wrote code to plot a square wave from a series of sine waves.
```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
t = np.linspace(0,4,1000)
sumwave = 0
# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases

for i in range(1,100,2):
  # compute a new sine function
  sine = a0*np.sin(w0*i*t)/i
  # plot the sine versus time
  plt.plot(t,sine)

  # add the new function to the sum
  sumwave = sumwave + sine

# plot the sumwave vs time
plt.plot(t,sumwave)
plt.xlabel('time')
plt.ylabel('amplitude')
plt.grid()
```
![Untitled](https://github.com/user-attachments/assets/776f7b62-bece-497b-99e2-0851cdfeebb6)

### Analyzing Sound of Musical Instruments
In this part, we used the Fourier transform to analyze sound of musical instruments.  The first step is to download the sound files and plot the waveforms
```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
load = np.loadtxt
piano = load('piano.txt')
trumpet = load('trumpet.txt')
# plot the waveforms
plt.figure(figsize=(10,5))
plt.subplot(2,1,1)
plt.plot(piano)
plt.subplot(2,1,2)
plt.plot(trumpet)
plt.tight_layout()
```
![Untitled](https://github.com/user-attachments/assets/ca659109-60ec-46a7-aa79-7f21db7c209b)
Then we feed both files through the rfft function:
```python
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano)
# set Ppiano to the absolute value of Ypiano
Ppiano = np.abs(Ypiano)
# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet)
# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = np.abs(Ytrumpet)
# calculate the time array
timearr = np.arange(len(piano))/44100
# calculate dt
dt = timearr[1] - timearr[0]
# calculate the frequency array
freq = np.fft.rfftfreq(len(piano), d = dt)
# convert the output from rfft to a frequency spectrum
freqpiano = np.fft.rfftfreq(len(piano), d = dt)
freqtrumpet = np.fft.rfftfreq(len(trumpet), d = dt)

# plot power vs frequency for piano
plt.figure(figsize=(10,5))
plt.subplot(2,1,1)
plt.plot(freqpiano,Ppiano)
plt.xlabel('frequency')
plt.ylabel('power')
plt.grid()
plt.xlim(0,5000)
# plot power vs frequency for trumpet
plt.subplot(2,1,2)
plt.plot(freqtrumpet,Ptrumpet)
plt.xlabel('frequency')
plt.ylabel('power')
plt.grid()
plt.xlim(0,10000)
plt.tight_layout()
```
![Untitled](https://github.com/user-attachments/assets/1a50623b-7053-4f3c-9118-f79dc3edb091)

### Lab 8.2
The first part of this section is to create our own FFT,
```python
# your function here
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  from numpy import zeros
  from cmath import exp,pi
  N = len(y)
  c = zeros(N//2+1,complex)
  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m]*exp(-2j*pi*n*m/N)
  return c
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```
![Untitled](https://github.com/user-attachments/assets/d64d5b1c-a20b-413f-a337-73b32a144312)
```python
# pass your y array into your dft function
Y = dft(sumwave)
# compare the output from your function with the output from np.fft.rfft
# plot the absolute value of the frequency spectrum for both
# plot your results using points
N = len(t)
dt = (t[1]-t[0])
frequency = np.fft.rfftfreq(N, d = dt)
plt.figure()
plt.plot(frequency[:N//2+1],np.abs(Y[:N//2+1]),'o',label='your dft')
plt.plot(frequency[:N//2+1],np.abs(np.fft.rfft(sumwave)[:N//2+1]),'x',label='np.fft.rfft')
plt.legend()
```
![Untitled](https://github.com/user-attachments/assets/99dbf827-7d48-42a0-a55d-212875a07d58)

Then we will plot the inverse Fourier transform for the summed cosine wave.
```python
# your code here
Y = np.fft.rfft(sumwave)
Yinv = np.fft.irfft(Y)
plt.figure()
plt.plot(t,sumwave,label='original')
plt.scatter(t,Yinv,label='recreated')
plt.legend()
plt.xlabel('time (s)')
plt.ylabel('amplitude')
```
![Untitled](https://github.com/user-attachments/assets/6e47eb6f-50c3-48a9-984a-9a790a2ad3a7)

Now, we can learn how to use the Fourier transform to filter out noise, we start with creating a complicated wave:
```python
# Your code here to construct input signal
f=np.array([1,10,15])
w=2*np.pi*f
A=[1, 1/10, 1/15]
t=np.linspace(0,4,1000)
f1=A[0]*np.cos(w[0]*t)
f2=A[1]*np.cos(w[1]*t)
f3=A[2]*np.cos(w[2]*t)
f=f1+f2+f3
# plot the input signal
plt.figure()
plt.plot(t,f)
plt.xlabel('time (s)')
plt.ylabel('amplitude')
```
We got
![Untitled](https://github.com/user-attachments/assets/764b0509-0ce4-4c18-b29b-d160a3f371b0)
Then, we can start to filter the noise of the wave:
```python
def filter_noise(f,fmax=1.5):
  # take the fft
  Y = np.fft.rfft(f)
  # filter noise - any frequencies above fmax
  N = len(f)
  dt = (t[1]-t[0])
  frequency = np.fft.rfftfreq(N, d = dt)
  Yfiltered = Y.copy()
  Yfiltered[frequency>fmax] = 0
  # take the ifft of the filtered wave
  yfiltered = np.fft.irfft(Yfiltered)
  # return results
  return yfiltered
plt.figure()
plt.plot(t,f,label='original')
plt.plot(t,filter_noise(f),label='filtered')
plt.legend()
plt.xlabel('time (s)')
plt.ylabel('amplitude')
```
![Untitled](https://github.com/user-attachments/assets/68ef86d9-654c-4ccf-974e-71cc010a34cd)

After that, we will analyze the different sound wave of musical instruments:
```python
# compare all 4 audio files in one figure with 4 rows and 1 column
samplerate_violin, signal_violin = wavfile.read('violin-C4.wav')
samplerate_trumpet, signal_trumpet = wavfile.read('trumpet-C4.wav')
samplerate_flute, signal_flute = wavfile.read('flute-C4.wav')
samplerate_piano, signal_piano = wavfile.read('piano-C4.wav')
plt.figure(figsize=(10,10))
plt.subplot(4,1,1)
N_piano = len(signal_piano)
T_piano = 1/samplerate_piano
t_piano = N_piano/samplerate_piano # length of recording
t_array_piano = np.arange(0,t_piano,T_piano)
plt.plot(t_array_piano,signal_piano)
plt.title("piano")
plt.xlabel("time (sec)")
plt.ylabel("amplitude_piano")
plt.subplot(4,1,2)
N_violin = len(signal_violin)
T_violin = 1/samplerate_violin
t_violin = N_violin/samplerate_violin # length of recording
t_array_violin = np.arange(0,t_violin,T_violin)
plt.plot(t_array_violin,signal_violin)
plt.title("violin")
plt.xlabel("time (sec)")
plt.ylabel("amplitude_violin")
plt.subplot(4,1,3)
N_trumpet = len(signal_trumpet)
T_trumpet = 1/samplerate_trumpet
t_trumpet = N_trumpet/samplerate_trumpet # length of recording
t_array_trumpet = np.arange(0,t_trumpet,T_trumpet)
plt.plot(t_array_trumpet,signal_trumpet)
plt.title("trumpet")
plt.xlabel("time (sec)")
plt.ylabel("amplitude_trumpet")
plt.subplot(4,1,4)
N_flute = len(signal_flute)
T_flute = 1/samplerate_flute
t_flute = N_flute/samplerate_flute # length of recording
t_array_flute = np.arange(0,t_flute,T_flute)
plt.plot(t_array_flute,signal_flute)
plt.title("flute")
plt.xlabel("time (sec)")
plt.ylabel("amplitude_flute")
```
![Untitled](https://github.com/user-attachments/assets/f41d309d-87fa-4efb-aef5-bae723d18a8e)
We can now plot the fft output for all four instruments:
```python
# plot the output from fft (plot power versus frequency) for all 4 instruments
plt.figure(figsize=(8,10))
plt.subplots_adjust(hspace=0.5)
plt.subplot(4,1,1)
Ypiano = np.fft.rfft(signal_piano)
dt = t_array_piano[1] - t_array_piano[0]
freq_piano = np.fft.rfftfreq(len(signal_piano),d = dt)
plt.plot(freq_piano,np.abs(Ypiano))
plt.title("piano")
plt.xlabel("frequency (Hz)")
plt.ylabel("power")

plt.subplot(4,1,2)
Yviolin = np.fft.rfft(signal_violin)
dt = t_array_violin[1] - t_array_violin[0]
freq_violin = np.fft.rfftfreq(len(signal_violin),d = dt)
plt.plot(freq_violin, np.abs(Yviolin))
plt.title("violin")
plt.xlabel("frequency (Hz)")
plt.ylabel("power")

plt.subplot(4,1,3)
Ytrumpet = np.fft.rfft(signal_trumpet)
dt = t_array_trumpet[1] - t_array_trumpet[0]
freq_trumpet = np.fft.rfftfreq(len(signal_trumpet),d = dt)
plt.plot(freq_trumpet,np.abs(Ytrumpet))
plt.title("trumpet")
plt.xlabel("frequency (Hz)")
plt.ylabel("power")

plt.subplot(4,1,4)
Yflute = np.fft.rfft(signal_flute)
dt = t_array_flute[1] - t_array_flute[0]
freq_flute = np.fft.rfftfreq(len(signal_flute),d = dt)
plt.plot(freq_flute,np.abs(Yflute))
plt.title("flute")
plt.xlabel("frequency (Hz)")
plt.ylabel("power")
```
![Untitled](https://github.com/user-attachments/assets/cac2b78a-3d1c-4bc7-9fe2-1af578dad609)
