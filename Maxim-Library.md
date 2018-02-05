
## `num` functions

**Operators**

The return value from all operators is pure.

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
pure num cos(num x)				cos of x
pure num sin(num x)				sin of x
pure num tan(num x)				tan of x
pure num acos(num x)				acos of x
pure num asin(num x)				asin of x
pure num atan(num x)				atan of x
pure num atan2(num y, num x)			atan of y/x with correct quadrant
pure num log(num x)				log_e(x)
pure num log2(num x)				log_2(x)
pure num log10(num x)				log_10(x)
pure num logb(num b, num x)			log_b(x)
pure num sqrt(num a)				sqrt of a
pure num hypot(num a, num b)			sqrt of a^2 + b^2
pure num ceil(num x)				round up value
pure num floor(num x)				round down value
pure num round(num x)				round value to nearest hole
pure num abs(num x)				absolute of x
pure num min(num ...x)				minimum value
pure num max(num ...x)				maximum value
pure num clamp(num x, num min, num max)	clamp x between min and max
pure num mix(num a, num b, num v)		mix between a and b by v
pure num step(num edge, num x)			returns 0 if x < edge, else 1
pure num if(num cond, num t, num f)		returns t if cond != 0, else f
pure num pan(num x, num pan)			pans a number to left and right
pure num left(num x)				returns a num with both channels equal to the left of x
pure num right(num x)				returns a num with both channels equal to the right of x
pure num combine(num left, num right)		returns a num with left of left, right of right
pure num swap(num x)				returns a num with left and right swapped
pure num sequence(num n, num ...x)		returns the interpolated nth param, modulo number of params

num noise(min=-1, max=1)			random number between min and max

const num E					natural
const num PI					pi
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

**Time**

```
num amplitude(num x)				calcules average amplitude of wave x
num delay(num x, const num d)		        returns x in d seconds
num resDelay(num x, num d, const num r)         returns x in d seconds, reserves size of r
num next(num x)					returns x in the next sample
num hold(num x, num gate, num else=0)		takes x on rising trig and returns it until trig falls
num accum(num x, num gate, num base=0)		accumulates x while trig is on, else returns else
```

## `midi` functions

```
// todo
```

