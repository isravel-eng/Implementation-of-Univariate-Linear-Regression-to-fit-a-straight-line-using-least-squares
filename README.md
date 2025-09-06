# Implementation of Univariate Linear Regression to fit a straight line using least squares

## Aim:
### To implement univariate Linear Regression to fit a straight line using least squares.

## Equipments Required:
### 1.Hardware – PCs
### 2.Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm:
### 1.Get the independent variable X and dependent variable Y.
### 2.Calculate the mean of the X -values and the mean of the Y -values.
### 3.Find the slope m of the line of best fit using the formula.
<img width="462" height="199" alt="image" src="https://github.com/user-attachments/assets/3664d6f8-89f6-4f3c-9548-cbc5b0752c36" />

### 4.Compute the y -intercept of the line by using the formula:
<img width="295" height="79" alt="image" src="https://github.com/user-attachments/assets/8f370c54-8f7f-479b-8851-aa2f7210348d" />

### 5.Use the slope m and the y -intercept to form the equation of the line.
### 6. Obtain the straight line equation Y=mX+b and plot the scatterplot.

## Program:
```python
import numpy as np 
import matplotlib.pyplot as plt

x=np.array([2,9,5,5,3,7,1,8,6,2])
y=np.array([69,98,82,77,71,84,55,94,84,64])

x_mean=np.mean(x)
y_mean=np.mean(y)

num = 0
denom=0
for i in range (len(x)):
    num+=(x[i]-x_mean)*(y[i]-y_mean)
    denom+=(x[i]-x_mean)**2
m=num/denom
b=y_mean-m*x_mean
print("Slope=",m,"Intercept=",b)

y_predicted = m*x+b
print("Y Predicted =", y_predicted)

plt.figure(figsize=(12,8))
plt.scatter(x,y,label='Data points')
plt.plot(x,y_predicted,color='red',linewidth=3,label='Regression Line')
plt.grid(True)
plt.show()
```

## Output:
<img width="1066" height="711" alt="Screenshot 2025-09-06 140549" src="https://github.com/user-attachments/assets/5e16b0be-3a8f-4cae-9679-1d90d016114b" />

## Result:
### Successfully implemented univariate Linear Regression to fit a straight line using least squares.


