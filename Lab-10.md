# Goal
Learn to use Python to generate random data and build models for a random walk in 1D and 2D.

# Overview
random walk in 1 dimension, random walk in 2D, and diffusion.

# Content
### Random Number
We created a function called rollDie that doesn't take any input but returns a number from one to six. Then call the function 10, 100, and 1000 times to simulate the random thoroughgoing of dies
```python
# your function rolldie here
def rolldie():
  return np.random.randint(1,7)
# call your function and make your plot here
rolls_10 = [rolldie() for _ in range(10)]
rolls_100 = [rolldie() for _ in range(100)]
rolls_1000 = [rolldie() for _ in range(1000)]

fig, axs = plt.subplots(1, 3, figsize=(15, 4))

axs[0].hist(rolls_10, bins=np.arange(1, 8)-0.5, edgecolor='black')
axs[0].set_title('10 Rolls')
axs[0].set_xticks(range(1, 7))

axs[1].hist(rolls_100, bins=np.arange(1, 8)-0.5, edgecolor='black')
axs[1].set_title('100 Rolls')
axs[1].set_xticks(range(1, 7))

axs[2].hist(rolls_1000, bins=np.arange(1, 8)-0.5, edgecolor='black')
axs[2].set_title('1000 Rolls')
axs[2].set_xticks(range(1, 7))

plt.tight_layout()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/e6933e82-0121-424a-9ae0-6f63dce68b82)
We can see from the three histograms that, as the sample size increased, the distribution is more equal.

### Random Walkers in One Dimension
We will start writing a code randomwalker, where walker can take a step of length 1 and that the direction is either left (negative) or right (positive).
```python
def randomwalker(Nsteps=100, stepsize=1):
  x = np.zeros(Nsteps)
  for i in range(Nsteps):
    rand = np.random.random()
    if rand < 0.5:
      x[i] = x[i-1] - stepsize
    else:
      x[i] = x[i-1] + stepsize
  return x
walker1 = randomwalker(100)
walker2 = randomwalker(100)
steps = np.arange(100)

# Plotting
plt.figure(figsize=(10, 6))
plt.plot(steps, walker1, 'o', label='Walker 1', markersize=4, alpha=0.7)
plt.plot(steps, walker2, 's', label='Walker 2', markersize=4, alpha=0.7)

plt.xlabel('Step Number')
plt.ylabel('Position')
plt.title('1D Random Walk: Two Walkers')
plt.legend()
plt.grid(True)
plt.show()
```
We use code to plot a diagram that shows the steps of two walkers in one dimension:
![Untitled](https://github.com/user-attachments/assets/8cbe8009-35a4-4e3c-9cee-327695bbeaf1)
We can then calculate the mean square distance for a large ensemble of walkers.
```python
walkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for _ in range(Nwalkers):
    x = randomwalker(Nsteps)
    xsq_sum += x**2
xsq_ave = xsq_sum / Nwalkers
steps = np.arange(Nsteps)
fit_coeffs = np.polyfit(steps, xsq_ave, deg=1)
fit_line = np.polyval(fit_coeffs, steps)
plt.figure(figsize=(10, 6))
plt.plot(steps, xsq_ave, label='⟨x²⟩ (average over 500 walkers)', color='blue', marker='o', markersize=3, linestyle='None')
plt.plot(steps, fit_line, label=f'Best-fit line: y = {fit_coeffs[0]:.2f}x + {fit_coeffs[1]:.2f}', color='red')

plt.xlabel('Step Number')
plt.ylabel('Mean Square Displacement ⟨x²⟩')
plt.title('Mean Square Displacement vs Step Number for 1D Random Walk')
plt.legend()
plt.grid(True)
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/6db1db9f-85ee-41e8-af56-3208d53f4abf)
We also found the best-fit line: y=1.01*x+0.71.

We will change the step size to see the different best-fit lines:
```python
step_sizes = [1, 2, 3, 4]
slopes = []

# Plot setup
plt.figure(figsize=(12, 8))

for i, size in enumerate(step_sizes):
    xsq_sum = np.zeros(Nsteps)

    for _ in range(Nwalkers):
        x = randomwalker(Nsteps, stepsize=size)
        xsq_sum += x**2

    xsq_ave = xsq_sum / Nwalkers
    coeffs = np.polyfit(steps, xsq_ave, deg=1)
    slope = coeffs[0]
    slopes.append(slope)

    plt.plot(steps, xsq_ave, label=f'Step size {size}, slope = {slope:.2f}')

# Plot formatting
plt.xlabel('Step Number')
plt.ylabel('Mean Square Displacement ⟨x²⟩')
plt.title('⟨x²⟩ vs Step Number for Different Step Sizes')
plt.legend()
plt.grid(True)
plt.show()

# Print slope table
print("Step Size\tSlope")
for size, slope in zip(step_sizes, slopes):
    print(f"{size}\t\t{slope:.2f}")
```
![Untitled](https://github.com/user-attachments/assets/98020a8e-98c5-42ec-9a8e-98f871bf871c)

### Random Walk in 2D
```python
def randomwalker2D(Nsteps=100, stepsize=1):
    theta = 2 * np.pi * np.random.random(Nsteps - 1)
    # x and y components of the step
    dx = stepsize * np.cos(theta)
    dy = stepsize * np.sin(theta)
    # Cumulative sum to get positions
    x = np.zeros(Nsteps)
    y = np.zeros(Nsteps)
    x[1:] = np.cumsum(dx)
    y[1:] = np.cumsum(dy)
    return x, y
Nwalkers = 500
Nsteps = 100
r2_sum = np.zeros(Nsteps)

# Simulate many walkers
for _ in range(Nwalkers):
    x, y = randomwalker2D(Nsteps)
    r2 = x**2 + y**2
    r2_sum += r2

# Average ⟨r²⟩
r2_avg = r2_sum / Nwalkers
steps = np.arange(Nsteps)

# Linear fit: ⟨r²⟩ vs step number
fit_coeffs = np.polyfit(steps, r2_avg, deg=1)
fit_line = np.polyval(fit_coeffs, steps)

# Plotting
plt.figure(figsize=(10, 6))
plt.plot(steps, r2_avg, 'o', markersize=3, label='⟨r²⟩ (average over 500 walkers)')
plt.plot(steps, fit_line, 'r-', label=f'Fit: y = {fit_coeffs[0]:.2f}x + {fit_coeffs[1]:.2f}')
plt.xlabel('Step Number (Time)')
plt.ylabel('Mean Square Displacement ⟨r²⟩')
plt.title('2D Random Walk: ⟨r²⟩ vs Step Number')
plt.grid(True)
plt.legend()
plt.show()

# Print the slope to show it's proportional to time
print(f"Slope of best-fit line: {fit_coeffs[0]:.2f}")
```
![Untitled](https://github.com/user-attachments/assets/d6e7cf14-870c-46de-8c59-541cecba1bcb)
The corresponding best-fit line is: y=0.92*x+0.64
```python
Nwalkers = 500
Nsteps = 100
steps = np.arange(Nsteps)
step_sizes = [1, 2, 3, 4]
slopes = []

plt.figure(figsize=(12, 8))

for size in step_sizes:
    r2_sum = np.zeros(Nsteps)

    for _ in range(Nwalkers):
        x, y = randomwalker2D(Nsteps, stepsize=size)
        r2 = x**2 + y**2
        r2_sum += r2

    r2_avg = r2_sum / Nwalkers
    coeffs = np.polyfit(steps, r2_avg, 1)  # Linear fit
    slope = coeffs[0]
    slopes.append(slope)

    # Plot ⟨r²⟩ for this step size
    plt.plot(steps, r2_avg, label=f'Step size {size}, slope = {slope:.2f}')

plt.xlabel('Step Number (Time)')
plt.ylabel('Mean Square Displacement ⟨r²⟩')
plt.title('⟨r²⟩ vs Step Number for Various Step Sizes (2D Random Walk)')
plt.legend()
plt.grid(True)
plt.show()

# Print results
print("Step Size\tSlope of ⟨r²⟩ vs t")
for size, slope in zip(step_sizes, slopes):
    print(f"{size}\t\t{slope:.2f}")
```
![Untitled](https://github.com/user-attachments/assets/40037cf7-9deb-4014-8b7c-9e019277ee46)

### Brownian Motion
We simulated the motion of a particle in a gas as it undergoes random collisions with gas molecules.
```python
def brownian2D(Nsteps=100, stepsize=1, L=10):
    x = np.zeros(Nsteps)
    y = np.zeros(Nsteps)

    # Start from center of box
    x[0] = y[0] = L / 2

    for i in range(1, Nsteps):
        step_accepted = False
        while not step_accepted:
            theta = 2 * np.pi * np.random.random()  # Random angle
            dx = stepsize * np.cos(theta)
            dy = stepsize * np.sin(theta)

            new_x = x[i-1] + dx
            new_y = y[i-1] + dy

            # Check boundaries
            if 0 <= new_x <= L and 0 <= new_y <= L:
                x[i] = new_x
                y[i] = new_y
                step_accepted = True  # Accept step
    return x, y
L = 10
steps_list = [100]

plt.figure(figsize=(12, 5))

for i, N in enumerate(steps_list):
    x, y = brownian2D(Nsteps=N, stepsize=0.5, L=L)
    plt.subplot(1, 2, i + 1)
    plt.plot(x, y, marker='o', markersize=2, linewidth=1)
    plt.title(f"Brownian Motion in 2D Box (N = {N} steps)")
    plt.xlim(0, L)
    plt.ylim(0, L)
    plt.xlabel("x")
    plt.ylabel("y")
    plt.grid(True)

plt.tight_layout()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/c7816d57-5481-446c-8f9c-75178ac1cac1)
We can increase the number of steps.
```python
L = 10
steps_list = [1000]

plt.figure(figsize=(12, 5))

for i, N in enumerate(steps_list):
    x, y = brownian2D(Nsteps=N, stepsize=0.5, L=L)
    plt.subplot(1, 2, i + 1)
    plt.plot(x, y, marker='o', markersize=2, linewidth=1)
    plt.title(f"Brownian Motion in 2D Box (N = {N} steps)")
    plt.xlim(0, L)
    plt.ylim(0, L)
    plt.xlabel("x")
    plt.ylabel("y")
    plt.grid(True)

plt.tight_layout()
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/da26f02b-73bc-4fcb-beb5-f80e4a32995c)
