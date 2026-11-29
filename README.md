<div align="center">

# MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY

## School of Engineering and Technology

<br>

<img width="154" height="157" alt="Mody_University_logo" src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" />


<br>

# DAA PROGRAMMING LAB

### LAB RECORD

<br><br>

**Student Name:** Nandani Singh
**Enrollment Number:** 240150

<br>

**Faculty Name:** Dr. P. K. Bishnoi

<br><br>

**Mody University of Science and Technology**
**School of Engineering and Technology**
Lakshmangarh, Rajasthan

</div>

---

<div style="page-break-after: always;"></div>

# INDEX

# INDEX

<table style="width:100%; border-collapse:collapse;">
  <tr>
    <th style="width:10%;">S. No.</th>
    <th style="width:65%;">Program</th>
    <th style="width:25%;">Link</th>
  </tr>

  <tr>
    <td>1</td>
    <td>A</td>
    <td><a href="#program-1-addition-of-two-numbers">Program 1</a></td>
  </tr>

  <tr>
    <td>2</td>
    <td>Largest of Three Numbers</td>
    <td><a href="#program-2-largest-of-three-numbers">Program 2</a></td>
  </tr>

  <tr>
    <td>3</td>
    <td>Factorial of a Number</td>
    <td><a href="#program-3-factorial-of-a-number">Program 3</a></td>
  </tr>

  <tr>
    <td>4</td>
    <td>Prime Number Check</td>
    <td><a href="#program-4-prime-number-check">Program 4</a></td>
  </tr>

  <tr>
    <td>5</td>
    <td>Fibonacci Series</td>
    <td><a href="#program-5-fibonacci-series">Program 5</a></td>
  </tr>
</table>


---

<div style="page-break-after: always;"></div>

# Program 1:Math function graph

## Aim

To implement functions of math modules in graph

## Program

```import matplotlib.pyplot as plt
import math

x = [1, 2, 3, 4, 5]
y = [10, 15, 13, 17, 20]

y1 = [math.log10(i) for i in x]
y2 = [i for i in x]
y3 = [i * math.log10(i) for i in x]
y4 = [i * i for i in x]

plt.plot(x, y, marker='o', label='y')
plt.plot(x, y1, marker='o', label='log10(x)')
plt.plot(x, y2, marker='o', label='x')
plt.plot(x, y3, marker='o', label='x log10(x)')
plt.plot(x, y4, marker='o', label='x²')

plt.title("Line Graph")
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.legend()
plt.grid(True)

plt.show()

```

##  Output

```<img width="665" height="465" alt="image" src="https://github.com/user-attachments/assets/8fbcea33-f019-40cd-a867-3581be51b3d6" />


```

[Back to Index](#index)

---

<div style="page-break-after: always;"></div>

# Program 2: Math Module Functions

## Aim

To implement math module functions.

## Program

```python
import math

# Square root
print("Square root of 25 is:", math.sqrt(25))

# Power
print("2 Power 4:", math.pow(2, 4))

# Ceiling value
print("Ceiling value of 4.2 =", math.ceil(4.2))

# Floor value
print("Floor value of 4.2 =", math.floor(4.2))

n = int(input("Enter a number: "))

# Factorial
print("Factorial n:", math.factorial(n))

# Log and log 10
print("Log n:", math.log(n))
print("Log10 (n)", math.log10(n))

# Sin, cos and tan
print("Sin n:", math.sin(n))
print("Cos n:", math.cos(n))
print("Tan n:", math.tan(n))

# Radians and degrees
print("n in radians:", math.radians(n))
print("n in degrees:", math.degrees(n))

# Greatest common divisor
print("Greatest common divisor of n and 57:", math.gcd(n, 57))

# Absolute value
print("Absolute value of n:", math.fabs(n))

```



