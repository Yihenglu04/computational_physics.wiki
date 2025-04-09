# Goal
The goal of Lab 8 is to learn what is Fourier transform and take Fourier transform of a wave that is the sum of three cosine functions, use it to analyze the number of sunspots vs. time, and analyze the frequencies and harmonic that give different instruments their different tone.

# Overview
## cosine waves
For this part, in order we have, summing cos functions and compute the Fourier Transform.
## Sunspots
This part contains, analyzing the periodicity in Sunspots, 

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

