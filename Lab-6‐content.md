#Goals
  
The goal of this weeks lab to is to use python to build a model for the planetary motion.  At the same time, we will see which the Euler or the Euler-Cromer method is better for build the model.

#Overview
 
We started with analyzing the planetary motion between Sun and the Earth on the board.  We learned the unit we would use in the lab, Astronomical Units (where 1 AU is the distance between the Earth and Sun).  We also made a few assumptions about the motion, the Sun assumed to be fixed at a point and the Earth is moving around it with a fixed circular orbital.

To use python to determine the motion between Sun and the Earth, we will create some function to do so, initialize, distance, calculate, make_plots, and main.

Then, we will use graphs to determine which Eular or Eular-Cromer method is better for the model.  At the same time, we changes a few value to see how they affect the orbital of the Earth.

#Main Content and Code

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

After we 