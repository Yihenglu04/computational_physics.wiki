# Goals
In lab 9, we will use Python to analyze earthquake data, especially the Mexico City Earthquake of 1985.

# Overview
The Mexico City Earthquake of 1985 created a massive damage to the Mexico City, especially buildings with floor 6-15 stories.  We will produce visual plots from the data about the Mexico City Earthquake, about the frequency, strength, and period of earth quick of the area.  We will also provide suggestions to the building code for Mexico City and the surrounding area.

# Content
### Earthquakes from 1984-1986
To begin with, we are provided with data about the magnitude and location of earthquakes happened from 1984 to 1986.
```python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
# your code to read in the file
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
# your code here
plt.scatter(equakes['longitude'], equakes['latitude'], s=equakes['mag']*1)
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title('Earthquakes from 1984-1986')
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/368c02f3-7bbd-4c7f-9588-c38a4e111138)

This graph showed us the distribution of earthquakes happened from 1984 to 1986, we can see that most earthquakes happened between around the edge of each continent.

Then we will make a histogram that shows the distribution of the magnitude of earthquakes happened from 1984 to 1986.
```python
# plot histogram of magnitudes
plt.hist(equakes['mag'], bins=np.arange(2,9,0.5), log=True)
plt.yscale('log')
plt.xlabel('magnitude')
plt.ylabel('count')
plt.title('Earthquakes from 1984-1986')
plt.show()

Allequakes = equakes['mag'] > 2.5
Ex_equakes = equakes['mag'] >= 8
numequakes = np.sum(Allequakes)
numEx_equakes = np.sum(Ex_equakes)
print(numequakes)
print(numEx_equakes)
print(numEx_equakes/numequakes*100)
```
![Untitled](https://github.com/user-attachments/assets/c6112775-6c19-4ddc-99e8-e7f463f78aef)
From the graph and Python calculation, we get that there were in total of 19358 earthquakes with a magnitude greater than 2.5 happened in this period of time, and only 2 of them has a magnitude greater then or equal to 8. Which is about 0.0103% of the total earthquakes.

### Analyze the Seismic Waves
We were provided with data from a seismograph that was located in Mexico City at the time of the earthquake.  It contained, n = measurement number, time of measurement, acceleration, velocity, and displacement.  Then, we can use python to use plots to show the data.
```python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv
# your code to read in the file use Table.read
mex1985 = Table.read('mex1985_waveform.csv')
# print the table so you can see the names of the columns
print(mex1985)

# plot the amplitude of acceleration, velocity, and displacement versus time
plt.subplot(3,1,1)
plt.plot(mex1985['time'], mex1985['accel'])
plt.xlabel('time (s)')
plt.ylabel('acceleration (cm/s^2)')
plt.title('Time Series Data')
plt.subplot(3,1,2)
plt.plot(mex1985['time'], mex1985['vel'])
plt.xlabel('time (s)')
plt.ylabel('velocity (cm/s)')
plt.subplot(3,1,3)
plt.plot(mex1985['time'], mex1985['displ'])
plt.xlabel('time (s)')
plt.ylabel('displacement (cm)')
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/41198499-7ac8-4c89-91f8-2edd201b8f0a)

Then we can zoom into the plots to see the oscillations showed by the data.
```python
plt.subplot(3,1,1)
plt.plot(mex1985['time'], mex1985['accel'])
plt.xlabel('time (s)')
plt.ylabel('acceleration (cm/s^2)')
plt.title('Time Series Data')
plt.xlim(45, 65)
plt.subplot(3,1,2)
plt.plot(mex1985['time'], mex1985['vel'])
plt.xlabel('time (s)')
plt.ylabel('velocity (cm/s)')
plt.xlim(45, 65)
plt.subplot(3,1,3)
plt.plot(mex1985['time'], mex1985['displ'])
plt.xlabel('time (s)')
plt.ylabel('displacement (cm)')
plt.xlim(45, 65)
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/9cdf483c-be96-430a-9151-05a0434507c2)
From these graphs, we get that the approximate period of the oscillations is 2 seconds.

In the next part, we will determine the frequency spectrum of the seismic data.
```python
# your code to calculate fft here
acceleration= np.fft.rfft(mex1985['accel'])
velocity= np.fft.rfft(mex1985['vel'])
displacement= np.fft.rfft(mex1985['displ'])
# your code to plot the results here for frequencies up to the Nyquist frequency
plt.figure(figsize=(15,15))
plt.subplot(3,1,1)
plt.plot(np.fft.rfftfreq(len(mex1985['accel']), d=mex1985['time'][1]-mex1985['time'][0]), np.abs(acceleration))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum_acceleration')
plt.subplot(3,1,2)
plt.plot(np.fft.rfftfreq(len(mex1985['vel']), d=mex1985['time'][1]-mex1985['time'][0]), np.abs(velocity))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum_velocity')
plt.subplot(3,1,3)
plt.plot(np.fft.rfftfreq(len(mex1985['displ']), d=mex1985['time'][1]-mex1985['time'][0]), np.abs(displacement))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum_displacement')
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/864a7129-86f4-4828-a0ed-06d703c4a852)
In order to obtain more accurate data, we will zoom into the graph.
```python
# your code to plot the results here for the frequency range where the amplitudes are large
plt.figure(figsize=(15,15))
plt.subplot(3,1,1)
plt.plot(np.fft.rfftfreq(len(mex1985['accel']), d=mex1985['time'][1]-mex1985['time'][0]), np.abs(acceleration))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum_acceleration')
plt.xlim(0, 2.5)
plt.subplot(3,1,2)
plt.plot(np.fft.rfftfreq(len(mex1985['vel']), d=mex1985['time'][1]-mex1985['time'][0]), np.abs(velocity))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum_velocity')
plt.xlim(0, 2.5)
plt.subplot(3,1,3)
plt.plot(np.fft.rfftfreq(len(mex1985['displ']), d=mex1985['time'][1]-mex1985['time'][0]), np.abs(displacement))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum_displacement')
plt.xlim(0, 2.5)
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/4471d7e3-4c96-42ae-9046-434678b29425)
From these graphs, we get that the amplitude reaches the maximum when frequency is around 0.5Hz, the range of frequencies that show large amplitudes is between 0.3 to 0.6Hz, the frequencies are the same for the acceleration, velocity, and displacement data, and the range of dominant frequencies of the acceleration is 1.66s to 3.33s.

### Recommending Changes in Construction Practices
At the beginning, we are provided with the equation: f0 = 10/N(stories), from the content above, the earthquakes around the Mexico City area has a frequency about 0.5Hz, then from the equation, we can get that the size buildings in that area should has 20 stories.

# Conclusion
In the lab, we see that most of the earthquakes happened around the edge of each continent.  And the chance of a massive destroy earth quick is 0.0103%.

Especially for the earthquakes happened around the Mexico City, the approximate period of the oscillation of earthquakes is 2 seconds, the frequency is about 0.3 to 0.6Hz, and frequencies of the acceleration is 1.66s to 3.33s.

Some recommendations to building in that area are: high buildings should have 20 floors and should Use lighter material to decrease the possible damage to people.