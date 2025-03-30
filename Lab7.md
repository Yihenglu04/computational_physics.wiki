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
Then, we will add conditions so that we are only determine a half circle:
```python
x_values = np.linspace(-2, 2, 100)
y_values = mycircle(x_values)
area = trap(y_values, x_values)
print(f"Area under the half circle: {area:.5f}")
```
The result is: Area under the half circle: 6.27644
## Part 3