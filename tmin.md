The approximation of **t<sub>min</sub>** is calculated as following:
```python
    tmin = xb*xb*MP*MP/(1-xb)
```
The full expression is calculated as following:
```python
    m12 =-Q2
    m22 = MP*MP
    m32 = MPI*MPI
    m42 = MP*MP

    e1cm = (W2 + m12 - m22) / (2*math.sqrt(W2))
    e3cm = (W2 + m32 - m42) / (2*math.sqrt(W2))

    if e1cm<=0 or e3cm<=0:
      continue
    p1cm = pow(e1cm,2)-m12
    p3cm = pow(e3cm,2)-m32
    if p1cm<=0 or p3cm<=0:
      continue
    p1cm = math.sqrt(p1cm)
    p3cm = math.sqrt(p3cm)

    tmin = -(pow(m12-m32-m22+m42,2)/4/W2 - pow(p1cm-p3cm,2))
```

The comparison between full expression of **t<sub>min</sub>** and its approximation is shown below for two **Q<sup>2</sup>** bins as a function of **x<sub>B</sub>**:

![](https://github.com/drewkenjo/hepgen/blob/wiki/images/tmin-0.png)
![](https://github.com/drewkenjo/hepgen/blob/wiki/images/tmin-1.png)


***

### Kinematic points that don't have valid t<sub>min</sub>
```
clas6.eta 3.77 0.513 nan
clas6.eta 3.77 0.514 nan
clas6.eta 3.77 0.513 nan
clas6.pi0 3.76 0.513 nan
clas6.pi0 3.76 0.514 nan
```