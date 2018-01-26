
## `num` functions

**Operators**

```
a + b	adds numbers
a - b	subtracts numbers
a * b	multiplies numbers
a / b	divides numbers
a % b	gets remainder of a / b
a ^ b	raises a to the power of b
```

**Math**

```
cos(x)			cos of x
sin(x)			sin of x
tan(x)			tan of x
acos(x)			acos of x
asin(x)			asin of x
atan(x)			atan of x
atan2(y, x)		atan of y/x with correct quadrant
log(x)			log_e(x)
log2(x)			log_2(x)
log10(x)		log_10(x)
logb(b, x)		log_b(x)
sqrt(a)			sqrt of a
hypot(a, b)		sqrt of a^2 + b^2
ceil(x)			round up value
floor(x)		round down value
round(x)		round value to nearest hole
abs(x)			absolute of x
min(...x)		minimum value
max(...x)		maximum value
clamp(x, min, max)	clamp x between min and max
mix(a, b, v)		mix between a and b by v
step(edge, x)		returns 0 if x < edge, else 1
noise(min=-1, max=1)	random number between min and max

E			natural
PI			pi
```

**Filters**

```
num lowBqFilter(num x, num freq, num q)			Lowpass biquad of x
num highBqFilter(num x, num freq, num q)		Highpass biquad of x
num peakBqFilter(num x, num freq, num q, num gain)	Peak biquad of x
num, num, num, num svFilter(num x, num freq, num q)	State-variable of x
```

**Generators**

```
num sinOsc(num freq, num phase)		a sine wave
num sqrOsc(num freq, num phase)		a square wave
num sawOsc(num freq, num phase)		a sawtooth wave
num triOsc(num freq, num phase)		a triangle wave
num rmpOsc(num freq, num phase)		a ramp wave
```

**Utilities**

```
num if(num cond, num t, num f)			returns t if cond != 0, else f
num, num pan(num x, num pan)			pans a number to left and right
num amplitude(num x)				calcules average amplitude of wave x
num delay(num x, num d, const num r=d)		returns x in d seconds, reserves size of r
num next(num x)					returns x in the next sample
num hold(num x, num gate, num else=0)		takes x on rising trig and returns it until trig falls
num accum(num x, num gate, num base=0)		accumulates x while trig is on, else returns else
num sequence(num n, num ...x)			returns the interpolated nth param, modulo number of params
```

## `midi` functions

```
// todo
```

