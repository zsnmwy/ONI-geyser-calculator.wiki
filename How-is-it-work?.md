Except `Leaky Oil Fissure`, the Average Yield of a geyser roughly equals `Daily Eruption` `x` `Active Percent` `(kg/600s)`.

These two parameters can't be reviewed directly in game, but can be calculated.

![](https://ws4.sinaimg.cn/large/006tKfTcgy1fr6gx1bz2cj30yt04jq44.jpg)

---

These two parameters are independent and uniform distribution.

Therefore, we can draw a rectangle in the coordinate system to represent the probability distribution of the `Average Yield`.

![](https://ws1.sinaimg.cn/large/006tKfTcgy1fr6gybmkuij30jw08yjr9.jpg)

`a`, `ka` means `min`, `max` `Daily Eruption`;

`b`, `mb` means `min`, `max` `Active Percent`.

![](https://latex.codecogs.com/svg.latex?%5Cfn_phv%20%5Clarge%20%5Cbegin%7Bcases%7D%20%26%20%5Ctext%7B%20%7D%20a%3DDaily%20Eruption%5Csim%20min%20%5C%5C%20%26%20%5Ctext%7B%20%7D%20ka%3DDaily%20Eruption%5Csim%20max%20%5C%5C%20%26%20%5Ctext%7B%20%7D%20b%3DActive%20Percent%5Csim%20min%20%5C%5C%20%26%20%5Ctext%7B%20%7D%20mb%3DActive%20Percent%5Csim%20max%20%5Cend%7Bcases%7D)

---

For a certain `Average Yield` `n`  

we can draw a line ![](https://latex.codecogs.com/svg.latex?%5Cfn_cs%20%5Clarge%20xy%3Dn)

The upper right area of the line has larger yield. 

The lower left area has lower yield.

![](https://ws3.sinaimg.cn/large/006tKfTcgy1fr6h1qqr7zj30jw08ymx6.jpg)

The area of the rectangle

 `s=(k-1)(m-1)ab`

![](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20s%3D%28k-1%29%28m-1%29ab)

z means the proportion of the lower left area to the total area of the rectangle
```
z=

When abk<n1, [n*ln(abkm/n)+n-abkm]/s+1

When abm<n2<abk, [n*ln(m)+(1-m)ab]/s

When n3<abm, [n*ln(n/ab)-n+ab]/s
```
![](https://latex.codecogs.com/svg.latex?%5Cfn_phv%20%5Clarge%20%5Cbegin%7Bcases%7D%20abk%3C%20n1%20%26%20%5Ctext%7B%20%7D%20z%3D%5Cfrac%7B%5Bn*ln%28%5Cfrac%7Babkm%7D%7Bn%7D%29%20&plus;%20n%20-%20abkm%20%5D%7D%7Bs%7D%20&plus;%201%20%5C%5C%20abn%3C%20n2%3C%20abk%20%26%20%5Ctext%7B%20%7D%20z%3D%5Cfrac%7B%5Bn*ln%28m%29&plus;%281-m%29ab%5D%7D%7Bs%7D%20%5C%5C%20n3%3C%20abm%20%26%20%5Ctext%7B%20%7D%20z%3D%5Cfrac%7B%5Bn*ln%28%5Cfrac%7Bn%7D%7Bab%7D%29-n&plus;ab%5D%7D%7Bs%7D%20%5Cend%7Bcases%7D)

Currently, for every kind of geyser

![](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20mb%20%3D%200.8%20%5C%3A%20%5C%3A%20%5C%3A%20%5C%3A%20%5C%3A%20b%3D0.4)
 
So ![](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20m%20%3D%202)

Assume ![](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20x%3D%5Cfrac%7Bn%7D%7Bab%7D) 

Now lets bring

![](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20m%20%3D%202%5C%2C%20%5C%2C%20%5C%2C%20%5C%2C%20%5C%2C%20%5C%2C%20x%3D%5Cfrac%7Bn%7D%7Bab%7D)

into the original formula and get a simplified formula

```
z=

When x<2,=[x*ln(x)-x+1]/(k-1)

When 2<x<k,=[x*ln(2)-1]/(k-1)

When k<x,=[x*ln(2k/x)+x-2k]/(k-1)+1
```
![](https://latex.codecogs.com/svg.latex?%5Cfn_phv%20%5Clarge%20%5Cbegin%7Bcases%7D%20x%3C2%20%26%20%5Ctext%7B%20%7D%20z%3D%5Cfrac%7B%5Bx*ln%28x%29-x&plus;1%5D%7D%7Bk-1%7D%5C%5C%202%3Cx%3Ck%20%26%20%5Ctext%7B%20%7D%20z%3D%5Cfrac%7B%5Bx*ln%282%29-1%5D%7D%7Bk-1%7D%20%5C%5C%20k%3Cx%20%26%20%5Ctext%7B%20%7D%20z%3D%5Cfrac%7B%5Bx*ln%28%5Cfrac%7B2k%7D%7Bx%7D%29&plus;x-2k%5D%7D%7Bk-1%7D&plus;1%20%5Cend%7Bcases%7D)

In this formula, z means how many percents of same type of geyser are exceeded by this geyser.

![](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20x%3D%5Cfrac%7BAverage%20%5C%2C%20%5C%2C%20Yield%20%5C%2C%20%5C%2C%20of%5C%2C%20%5C%2C%20this%20%5C%2C%20%5C%2C%20geyser%7D%7BMin%20%5C%2C%20%5C%2C%20Yield%20%5C%2C%20%5C%2C%20of%5C%2C%20%5C%2C%20same%5C%2C%20%5C%2C%20type%5C%2C%20%5C%2C%20of%5C%2C%20%5C%2C%20geyser%7D)

![](https://latex.codecogs.com/svg.latex?%5Cfn_cm%20%5Clarge%20k%3D%5Cfrac%7BMax%5C%2C%20%5C%2C%20Daily%20%5C%2C%20%5C%2C%20Eruption%5C%2C%20%5C%2C%20of%20%5C%2C%20%5C%2C%20same%20%5C%2C%20%5C%2C%20type%5C%2C%20%5C%2C%20of%20%5C%2C%20%5C%2C%20geyser%7D%7BMin%5C%2C%20%5C%2C%20Daily%5C%2C%20%5C%2C%20Eruption%20%5C%2C%20%5C%2C%20of%5C%2C%20%5C%2C%20same%5C%2C%20%5C%2C%20type%5C%2C%20%5C%2C%20of%5C%2C%20%5C%2C%20geyser%20%7D)