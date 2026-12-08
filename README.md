# EXPERIMENT 2: FITTING POISSON DISTRIBUTION

**Date:** 28/10/2026

## 1. AIM

To fit Poisson distribution for the arrival of objects per minute from the feeder.

## 2. SOFTWARE REQUIRED

- Python
- NumPy Library
- SciPy Library
- Visual Components Tool

## 3. THEORY

The Poisson distribution is a discrete probability distribution that describes the number of events occurring in a given time interval, when the average rate of occurrence is known.

The Poisson distribution is used to calculate the probability of a given number of events occurring within a fixed interval of time or space.

### Properties of Poisson Distribution

1. An event can occur any number of times during a time period.
2. Events occur independently.
3. The rate of occurrence is constant.
4. The probability of an event occurring is proportional to the length of the time period.

### Poisson Probability Formula

The probability of exactly \(x\) events occurring is given by:

$$
P(X=x)=\frac{e^{-\lambda}\lambda^x}{x!}
$$

Where:

- \(P(X=x)\) = Probability of exactly \(x\) events
- \(\lambda\) = Mean number of events per interval
- \(x\) = Number of events
- \(e\) = Euler's number (approximately 2.71828)
- \(x!\) = Factorial of \(x\)

### Mean of Poisson Distribution

$$
\lambda=\frac{\sum xf}{N}
$$

### Expected Frequency

$$
E_x=N\times P(X=x)
$$

### Chi-Square Test

The calculated Chi-square value is:

$$
\chi^2=\sum\frac{(O_x-E_x)^2}{E_x}
$$

Where:

- \(O_x\) = Observed frequency
- \(E_x\) = Expected frequency

The calculated Chi-square value is compared with the table value to test whether the given data fits the Poisson distribution.

## 4. PROCEDURE

1. Enter the observed arrival data from the feeder.
2. Construct the frequency distribution for the given data.
3. Calculate the mean arrival rate using:

   $$
   \lambda=\frac{\sum xf}{N}
   $$

4. Calculate the Poisson probability for each value using:

   $$
   P(X=x)=\frac{e^{-\lambda}\lambda^x}{x!}
   $$

5. Calculate the expected frequency using:

   $$
   E_x=N\times P(X=x)
   $$

6. Calculate the Chi-square value using:

   $$
   \chi^2=\sum\frac{(O_x-E_x)^2}{E_x}
   $$

7. Find the table value of Chi-square at 1% level of significance.
8. Compare the calculated value with the table value and decide whether the given data follows the Poisson distribution.

## 5. PYTHON PROGRAM

```python
import numpy as np
import math
import scipy.stats

L = [int(i) for i in input().split()]

N = len(L)
M = max(L)

X = list()
f = list()

for i in range(M + 1):
    c = 0
    for j in range(N):
        if L[j] == i:
            c = c + 1

    f.append(c)
    X.append(i)

sf = np.sum(f)

p = list()
for i in range(M + 1):
    p.append(f[i] / sf)

mean = np.inner(X, p)

p = list()
E = list()
xi = list()

print("X P(X=x) Obs.Fr Exp.Fr xi")
print("--------------------------")

for x in range(M + 1):
    p.append(math.exp(-mean) * mean**x / math.factorial(x))
    E.append(p[x] * sf)

    if E[x] > 0:
        xi.append((f[x] - E[x])**2 / E[x])
    else:
        xi.append(0)

    print("%2.2f %2.3f %4.2f %3.2f %3.2f"
          % (x, p[x], f[x], E[x], xi[x]))

print("--------------------------")

cal_chi2_sq = np.sum(xi)

print("Calculated value of Chi square is %4.2f"
      % cal_chi2_sq)

table_chi2 = scipy.stats.chi2.ppf(1 - .01, df=M)

print("Table value of chi square at 1 level is %4.2f"
      % table_chi2)

if cal_chi2_sq < table_chi2:
    print("The given data can be fitted in Poisson Distribution at 1% LOS")
else:
    print("The given data cannot be fitted in Poisson Distribution at 1% LOS")
```

## 6. OUTPUT

<img width="903" height="437" alt="image" src="https://github.com/user-attachments/assets/afd666db-5f32-4815-bba4-d04b2c8288e6" />


## 7. RESULT

Thus, the Poisson distribution is fitted for the objects arriving from the feeder per minute, and the given data is tested using the Chi-square test at 1% level of significance..
