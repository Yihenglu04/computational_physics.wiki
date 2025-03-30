# Goal

There are many approaches to determining the area under a curve, one of the methods is the trapezoid method.  So we will use Python to build code for the trapezoid method to determine the area under a function.

# Overview

We will start with understanding what the trapezoid method is, this method measures the area under the curve by separating the area into multiple parts and converting all parts into trapezoid shape, then adding up the area of all trapezoids.  The first part is writing down a function for the trapezoid integrating method.  Part two is the area under a half circle.  Part three is integral of the Gaussian distribution.  Part four is using Python built-in functions.  Part five is calculating area using Monte Carlo.

# Main Content and Code

## Part 1
In part one, we wrote a function called trap to calculate the area of a trapezoid.
```python
def trap(y_values, x_values):
  dx = x_values[1] - x_values[0]  # Step size (assuming uniform spacing)
  integral = np.sum((y_values[:-1] + y_values[1:]) / 2 * dx)  # Trapezoid formula
  return integral
```
## Part 2
In this part, we will calculate the area under a half circle.  To begin with, we use the general equation for a circle: r^2=x^2+y^2, we get that f(x)=y=(2^2-x^2)^(1/2).  We name this function as mycircle:
```python
def mycircle(x, r=2):
  y = np.sqrt(r**2 - np.square(x))
  return y
```
Then, we will use the trap function to determine the area of the half circle:
```python
x_values = np.linspace(-2, 2, 100)
y_values = mycircle(x_values)
area = trap(y_values, x_values)
print(f"Area under the half circle: {area:.5f}")
```
The result is: Area under the half circle: 6.27644

After getting this result, we will compare it with the actual area of the half circle to see to percent error of our answer, we get a percent error: 0.1074%
```python
accepted_area = np.pi * 2
percent_error = (np.abs(accepted_area - area) / accepted_area) * 100
print(f"Percent error: {percent_error:.4f}%")
```

In the next step, we divided x into 1000 steps instead of 100.  We obtained a more accurate area and lower percent error: area = 6.28297, percent error = 0.0034%.
```python
x_values_1000 = np.linspace(-2, 2, 1000)
y_values_1000 = mycircle(x_values_1000)
area_1000 = trap(y_values_1000, x_values_1000)
print(f"Area under the half circle: {area_1000:.5f}")
percent_error_1000 = (np.abs(accepted_area - area_1000) / accepted_area) * 100
print(f"Percent error: {percent_error_1000:.4f}%")
```

## Part 3
In this part, we will do the integral of the Gaussian Distribution.  We start with defining the mygauss function:
```python
def mygauss(x, mean, sigma):
  return 1 / (np.sqrt(2 * np.pi) * sigma) * np.exp(-0.5 * ((x - mean) / sigma) ** 2)
```
We can start our integration of Gaussian, the first one is integrated in the range −σ≤x≤σ, we get area under the Gaussian: 0.68267 and percent error: 31.7327%
```python
sigma = 1
mean = 0
x_values_1sigma = np.linspace(-sigma, sigma, 100)
y_values_1sigma = mygauss(x_values_1sigma, mean, sigma)
area_1sigma = trap(y_values_1sigma, x_values_1sigma)
print(f"Area under the gaussian: {area_1sigma:.5f}")
percent_error_1sigma = (np.abs(1 - area_1sigma) / 1) * 100
print(f"Percent error: {percent_error_1sigma:.4f}%")
```
Then −2σ≤x≤2σ, we get the area under the Gaussian: 0.95447 and percent error: 4.5530%
```python
x_values_2sigma = np.linspace(-sigma*2, sigma*2, 100)
y_values_2sigma = mygauss(x_values_2sigma, mean, sigma)
area_2sigma = trap(y_values_2sigma, x_values_2sigma)
print(f"Area under the gaussian: {area_2sigma:.5f}")
percent_error_2sigma = (np.abs(1 - area_2sigma) / 1) * 100
print(f"Percent error: {percent_error_2sigma:.4f}%")
```
Lastly, −3σ≤x≤3σ.  We get the area under the Gaussian: 0.99729 and percent error: 0.2708%

## Part 4
