
## `num` functions

A `num` value is a left/right signal, a form, and an active value.

**Operators**

The return value from all operators is pure.

```
Active if either input is:
[T] num ([T] num a) + (num b)	adds numbers
[T] num ([T] num a) - (num b)	subtracts numbers
[T] num ([T] num a) & (num b)	bitwise-ANDs numbers
[T] num ([T] num a) | (num b)	bitwise-ORs numbers
[T] num ([T] num a) ^^ (num b)	bitwise-XORs numbers

Active if both inputs are:
[T] num ([T] num a) * (num b)	multiplies numbers
[T] num ([T] num a) / (num b)	divides numbers
[T] num ([T] num a) % (num b)	gets remainder of a / b

Active if left input is:
[T] num ([T] num a) ^ (num b)	raises a to the power of b

Active if either input and condition is:
[lin] num (num a) == (num b)	finds if numbers are equal
[lin] num (num a) != (num b)	finds if numbers are not equal
[lin] num (num a) > (num b)	finds if a is greater than b
[lin] num (num a) < (num b)	finds if a is less than b
[lin] num (num a) >= (num b)	finds if a is greater than or equal to b
[lin] num (num a) <= (num b)	finds if a is less than or equal to b
[lin] num (num a) || (num b)	finds if either number is not 0

Active if both inputs and condition is:
[lin] num (num a) && (num b)	finds if both numbers are not 0
```

**Math**

Output is active when input is.

```
pure [T] num cos([T] num x)				cos of x
pure [T] num sin([T] num x)				sin of x
pure [T] num tan([T] num x)				tan of x
pure [T] num acos([T]num x)				acos of x
pure [T] num asin([T] num x)				asin of x
pure [T] num atan([T] num x)				atan of x
pure [lin] num atan2(num y, num x)			atan of y/x with correct quadrant
pure [T] num log([T] num x)				log_e(x)
pure [T] num log2([T] num x)				log_2(x)
pure [T] num log10([T] num x)				log_10(x)
pure [T] num logb([T] num x, num b)			log_b(x)
pure [T] num sqrt([T] num a)				sqrt of a
pure [lin] num hypot(num a, num b)			sqrt of a^2 + b^2
pure [T] num ceil([T] num x)				round up value
pure [T] num floor([T] num x)				round down value
pure [T] num round([T] num x)				round value to nearest hole
pure [T] num abs([T] num x)				absolute of x
pure [T] num toRad([T] num deg)				converts degrees to radians
pure [T] num toDeg([T] num rad)				converts radians to degrees
pure [T] num min([T] num ...x)				minimum value
pure [T] num max([T] num ...x)				maximum value
pure [T] num clamp([T] num x, num min, num max)	clamp x between min and max
pure [lin] num sequence(num n, num ...x)		returns the interpolated nth param, modulo number of params
pure [lin] num mix(num n, num ...x)			alias of sequence
pure [T] num pan([T] num x, num pan)			pans a number to left and right
pure [T] num left([T] num x)				returns a num with both channels equal to the left of x
pure [T] num right([T] num x)				returns a num with both channels equal to the right of x
pure [lin] num combine(num left, num right)		returns a num with left of left, right of right
pure [T] num swap([T] num x)				returns a num with left and right swapped
[lin] num noise(num min=-1, num max=1)			random number between min and max
[lin] num active(num x)					whether the active flag is enabled
[T] num withActive([T] num x, num active)		returns x with custom active flag

const num E					natural
const num PI					pi
```

**Filters**

Output is active when input is.

```
[T] num lowBqFilter([T] num x, num freq, num q)				Lowpass biquad of x
[T] num highBqFilter([T] num x, num freq, num q)			Highpass biquad of x
[T] num peakBqFilter([T] num x, num freq, num q, num gain)		Peak biquad of x
[T] num, [T] num, [T] num, [T] num svFilter([T] num x, num freq, num q)	State-variable of x
```

**Generators**

Output is always active.

```
[osc] num sinOsc(num freq, num phase)		a sine wave
[osc] num sqrOsc(num freq, num phase)		a square wave
[osc] num sawOsc(num freq, num phase)		a sawtooth wave
[osc] num triOsc(num freq, num phase)		a triangle wave
[osc] num rmpOsc(num freq, num phase)		a ramp wave
```

**Time**

```
[lin] num amplitude(num x)					calcules average amplitude of wave x
[T] num delay([T] num x, num d, const num r)			returns x in d*r seconds (note: form is not delayed)
[T] num delay([T] num x, const num d)				equivalent to `delay(x, 1, d)`
[T] num next([T] num x)						returns x in the next sample
[T/F] num hold([T] num x, num gate, [F] num else=0)		takes x on rising trig and returns it until trig falls
[T/F] num accum([T] num x, num gate, [F] num base=0)		accumulates x while trig is on, else returns base
```

## `midi` functions

A `midi` value is an event type, channel ID, note, and parameter - in other words, the most recent event that occurred. Various functions can either split this into channels and voices, and get other note and channel details.

Midi values internally hold MIDI events such as note on/note off/etc - the value of a midi value is the most recent event that occurred. This allows a single midi value to transmit data for multiple channels and voices, however is rather useless for actual use -- hence, midi values are read as the current state (latest note that came on, latest pitch wheel value, etc). Conversion between these is rather trivial, and is performed as required by each function.

Note that `midi` values _aren't_ dual-channel like `num`s. For any case where a `num` is passed into a midi function, only the left channels value will be used.

**Operators**

```
midi (midi a) + (midi b)	combines midi events
```

**Splitting**

```
midi channel(midi input, num channel)		gets midi events going to a specific channel
midi[] voices(midi input, num[] lastActive)	puts the midi input into voices, lastActive is a list of bools indicating which voices were active (for re-assignment)
```

**Reading**

```
[note] num note(midi input)			gets the most recently played note
[lin] num velocity(midi input)			gets the velocity of the note
[lin] num active(midi input)			gets whether or not the note is active
[lin] num aftertouch(midi input)		gets the most recently set aftertouch value
[lin] num pitchWheel(midi input)		gets the most recently set pitch wheel value
```

**Creating**

```
midi setChannel(midi input, num channel)
midi setNote(num note, num velocity)
midi setNoteOff(midi input)
midi setAftertouch(num x)
midi setPitchWheel(num x)
```

**Combining**

```
midi intersect(midi a, midi b)	combines midi events
midi exclude(midi a, midi b)	gets events from A unless they're the same note as in B
midi fold(midi ...)		returns midi events from the first active stream
```