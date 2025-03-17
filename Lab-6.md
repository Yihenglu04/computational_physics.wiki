# Goals
  
The goal of this weeks lab to is to use python to build a model for the planetary motion.  At the same time, we will see which the Euler or the Euler-Cromer method is better for build the model.

# Overview
 
We started with analyzing the planetary motion between Sun and the Earth on the board.  We learned the unit we would use in the lab, Astronomical Units (where 1 AU is the distance between the Earth and Sun).  We also made a few assumptions about the motion, the Sun assumed to be fixed at a point and the Earth is moving around it with a fixed circular orbital.

To use python to determine the motion between Sun and the Earth, we will create some function to do so, initialize, distance, calculate, make_plots, and main.

Then, we will use graphs to determine which Eular or Eular-Cromer method is better for the model.  At the same time, we changes a few value to see how they affect the orbital of the Earth.

# Main Content and Code

To begin with, we created the initial function.  The initial function can help us to state all the variables we needed for the model.  In this case, we initialized our time, x position, y position, x velocity, and y velocity arrays.  The code for the initialize function is:
```python
# write your initialize function here
def initialize(x0, y0, v0x, v0y, tmax, dt):
  # Calculate number of time steps
  nsteps = int(tmax/dt)
  # Initialize arrays with zeros
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)
  # Set initial conditions
  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y
  return tarr, xarr, yarr, vxarr, vyarr
```
The next step is to write the distance function, the purpose of this function is to calculate the distance between Sun and the Earth, r=(x^2+y^2).  The code is:
```python
# write your distance function here
def distance(x, y):
  r = np.sqrt(x**2 + y**2)
  return r
```

The next function is the calculate the function.  In this function, we will also determine the acceleration in the x acceleration and the y acceleration.  In order to do so, we will change G*Msun into 4*pi^2.  The code will include both the Euler-Cromer method and the Euler method.  When cromer=true, we will use the Euler-Cromer method, cromer=false we will use the Euler method.
```python
# write your calculate function
def calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer=True):
  for i in range(len(tarr)-1):
    tarr[i+1] = tarr[i] + dt
    # Compute acceleration (assuming inverse square law with G*M = 4 * pi^2 in AU^3/yr^2)
    ax = - (4 * np.pi**2 * xarr[i]) /distance(xarr[i], yarr[i])**3
    ay = - (4 * np.pi**2 * yarr[i]) /distance(xarr[i], yarr[i])**3
    if cromer:
            vxarr[i + 1] = vxarr[i] + ax * dt
            vyarr[i + 1] = vyarr[i] + ay * dt
            xarr[i + 1] = xarr[i] + vxarr[i + 1] * dt
            yarr[i + 1] = yarr[i] + vyarr[i + 1] * dt
    else:
            xarr[i + 1] = xarr[i] + vxarr[i] * dt
            yarr[i + 1] = yarr[i] + vyarr[i] * dt
            vxarr[i + 1] = vxarr[i] + ax * dt
            vyarr[i + 1] = vyarr[i] + ay * dt

  return tarr, xarr, yarr, vxarr, vyarr
```

Now we can create the make_plot function, this include three plots.  The first graph shows the relationship between the x, y position and time.  The second graph show the x, y, and radius vs. time.  The third graph show the vx, vy, and v vs. time.  The code is:
```python
# write your make_plots function here
def make_plots(tarr, xarr, yarr, vxarr, vyarr):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  #First plot: y vs. x with time as color
  plt.subplot(1, 3, 1)
  plt.scatter(xarr, yarr, c=tarr, s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.xlabel("x position (AU)")
  plt.ylabel("y position (AU)")
  plt.title("Orbit of Earth")
  #second plot: x, y, and radius vs time
  plt.subplot(1,3,2)
  plt.plot(tarr, xarr, label='x')
  plt.plot(tarr, yarr, label='y')
  plt.plot(tarr, np.sqrt(xarr**2+yarr**2), label='r')
  plt.xlabel('Time (yr)')
  plt.ylabel('Position (AU)')
  plt.title('Earth Position vs. Time')
  plt.legend()
  #third plot: vx, vy, and v vs time
  plt.subplot(1,3,3)
  plt.plot(tarr, vxarr, label='vx')
  plt.plot(tarr, vyarr, label='vy')
  plt.plot(tarr, np.sqrt(vxarr**2+vyarr**2), label='v')
  plt.xlabel('Time (yr)')
  plt.ylabel('Velocity (AU/yr)')
  plt.title('Earth Velocity vs. Time')
  plt.legend()
  plt.show()
  return
```
We now create the main function, this function will put all previous initialize, calculate, and make_plots functions together.
```python
# write your main function here
def main(x0, y0, v0x, v0y, tmax, dt, cromer=True):
  tarr, xarr, yarr, vxarr, vyarr = initialize(x0, y0, v0x, v0y, tmax, dt)
  tarr, xarr, yarr, vxarr, vyarr = calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer)
  make_plots(tarr, xarr, yarr, vxarr, vyarr)
  return tarr, xarr, yarr, vxarr, vyarr
```
Now we will plot the first three plots.  The initial conditions are: x0=1, y0=0, v0x=0, v0y=2*np.pi, tmax=1, and dt=0.001.  The code is:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.001 # time step in years
# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt)
```
The graphs are:
![Untitled](https://github.com/user-attachments/assets/e5de5526-3ad6-4094-9989-381588ddebc0)
From the graph, we can see that the Earth's orbit is a circle. The green line in the second graph shows the redius of the Earth to the Sun, we can see it remains around a constant value. The speed of the Earth is also remains around a constant value.

Next we changes the initial velocity of the Earth, I change the initial velocity into 2.7*np.pi and remain other conditions. The next plots will with a condition of initial velocity 2*np.pi-1.  So the code and graphs are:
```python
# write your code here to increase the initial velocity by one
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2.7* np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.001 # time step in years
# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt)
```
![Untitled](https://github.com/user-attachments/assets/6076135f-97f9-49bc-805a-26b431cdcf84)
```python
# write code to decrease initial velocity by one
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi-1 # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.001 # time step in years
# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt)
```
![Untitled](https://github.com/user-attachments/assets/c75f9e6d-d2f1-482c-bfa2-0821ffc83975)
From these graphs, we can that when the speed increases, the distance between Earth and Sun will increase with time. The Earth's speed will decrease with time. So the relationship between speed and distance from the Sun is that as the distance increases, the speed will decrease.  The distance will decrease and increase with time. The speed of Earth is also increase then decrease. When the distance decreases, the speed will increase. When the distance increases, the speed will decrease.  When the speed is 2pi, The orbital is more like a circle. The real case is that the orbital is an elliptical orbit, this orbital is not circle, because the speed is smaller than 2pi.

Now, we will compare the Euler-Cromer method and the Euler method.  We extended the time into three years,
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 3 # time in years
dt = 0.001 # time step in years
# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt)
```
![Untitled](https://github.com/user-attachments/assets/2d6cf873-f26d-41de-ba8f-b8f51089a3e1)
We can see under the Euler-Cromer method, the all orbital, distance, and velocity are stable.

We can see the orbit with the Euler method,
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.001# time step in years
# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=False)
```
![Untitled](https://github.com/user-attachments/assets/16c1a4e0-e8b1-42ff-9344-85748d1d7f5e)
With the Euler method, the orbit is not stable and the position will increase with time and the speed will decrease with time.  Thus, Euler-Cromer method is better than the Euler method.

## Mars
In the end, we will use the the code into the condition for Mars.  Which the distance is 1.52AU, initial velocity is 2*np.pi*1.52/1.88, and the time is 1.88 years.
```python
#For Mars
x0 = 1.52 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi*1.52/1.88 # initial y velocity in AU/yr
tmax = 1.88 # time in years
dt = 0.001 # time step in years
# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt)
```
![Untitled](https://github.com/user-attachments/assets/181454b9-a733-4add-ad0d-9c449d1640da)
And we can see this code is a good fit.