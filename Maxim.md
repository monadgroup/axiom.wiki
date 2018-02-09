
Maxim is the scripting language that is used to program nodes.

Language goals:

 - Easily use low-level DSP concepts
 - Bind values to UI controls
 - Support various types of values
 - Allow conversions between types of numbers

The following value types are supported:

 - `num`
 - `midi`

A `num` value actually consists of two values, one for left channel and one for right. A `midi` value is a stream of note data. Both types can be operated on, and have various functions for use.

There are UI controls, which are displayed inside the node in the form of knobs, sliders, buttons, graph editors and scopes for `num`; keyboards and piano rolls for `midi`. These controls should be able to be 'bound' to a value inside the language, allowing the value to affect the control state, and vice versa. Additionally, controls can be 'bound' across multiple nodes with wires. Hence, wires are effectively two-way, although they typically are used in a one-directional manner. There is also a plug control, which does not display a value or allow modification, but allows binding from a wire to a value in the language.

## Basic Syntax

The language mostly follows C-like syntax, with some differences:

 - Variables are declared when first assigned (no `var`), types are inferenced
 - No semicolons
 - No flow control - this includes if, for, while, switch, etc.
 - No function declarations - only built-in functions may be used
 - Single-line comments are defined with `#`, multiline with `/* */`

Variables have the following attributes, all of which are inferenced.

 - Constant: if marked as constant, will always have the same value
 - Type: type of value, can be `num` or `midi`.

Functions have the following attributes:

 - Purity: if marked as pure, return type will be `const` if all inputs are `const`.
 - Return types: the types of values returned by the function (functions can have multiple return values)
 - Parameter list

Parameters have the following attributes:

 - Constant: if marked as constant, a `const` type must be used.
 - Type: type of value that must be used, can be `num` or `midi`.
 - Default: if provided, a default value that can be used if no value is provided on call. No parameters without defaults can appear after those with defaults.
 - Variadic: the last parameter may be marked as variadic, meaning any number of values can be passed in (this is typed though).

The list of operators, functions and constants is documented in the [[Maxim Library]] page.

Some notes on the semantics of multiple return values:

 - If the result of a function returning multiple values is passed as an argument in a function, the return values will be 'spread'. That is,
     ```
     # assuming `num, num getValues()` is a function, and `takeValues(num, num)` is a function
     takeValues(getValues())
     ```
     is equivalent to
     ```
     a, b = getValues()
     takeValues(a, b)
     ```

 - 'void' functions (i.e. ones that don't return a value), simply don't have any return types. There currently aren't any cases of this in the standard library since it doesn't make much sense for DSP, but it could potentially happen.

It's also possible to have arrays of values, always 16 values wide. There is also a special type of control, called an `extract` control - this is the _only_ type of control that can contain an array value (and can only ever contain arrays). Anything connected to an extract control becomes an 'extractor', which is instantiated for each item in the array - any nodes connected to extractors become extractors themselves, unless the connection is through an extract control.

## Form

Alongside a type, values also have various 'tags'. For example, `num` values have a tag specifying their form, which is used to optionally convert between different types of floating-point value.

For example, if we have a note value and wish to convert it to a frequency:

```
n = :A6
f = [freq] n

# or just
f = [freq] :A6
```

Note that these conversions must be explicit, and variable declarations do not intrinsically have a tag (like they might have a type) - rather, tags are associated with the actual value passed around. This means that, for example:

```
n = :A6
out = sinWave(n)
```

Will give a wave at the frequency of the MIDI value of `A6`, as opposed to a wave at the frequency of the note `A6`. To do that, we would need to write this:

```
n = :A6
out = sinWave([freq] n)
```

You can change a value to have a certain form without converting with the `->` operator:

```
n = 5
out = sinWave([freq] n->[note])
```

There are various short-hand postfixes that can be added to a value to specify it is of a specific type. For example,

```
y = 10Hz
```

Tags can also have parameters, for example to specify a frequency range when converting from 0->1 to a frequency:

```
n = [lin 0, 1] 0.5      # a linear value between 0 and 1
f = [freq 0Hz, 20KHz] n # a frequency between 0Hz and 20KHz
```

This is equivalent to:

```
n = [0, 1] 0.5
f = [freq 0Hz, 20KHz] n
```

As `lin` is the default form. Or alternatively just:

```
n = 0.5
f = [freq 0Hz, 20KHz] n
```

Note that tag parameters work identically to function parameters, in that forms are ignored. In this case, however, specifying `K` as it modifies the value (multiplies by 1000), and `Hz` is present to make the sample easier to read. The snippet below is identical in behaviour.

```
n = 0.5
f = [freq 0, 20000] n
```

As `0, 1` are the default values for arguments to `lin`.

Below is a list of all available forms, and potential conversions. If a conversion is not specified, it is a direct one.

 - `lin [min=0], [max=1]`: a linear value between `[min]` and `[max]` (note that the value doesn't have to fall in this range, it's simply used for conversions that require a range.
    - conversion from `freq` applies log curve of `remapped log_fmax(x)`.
    - conversion from `db` applies power curve of `remapped (x / 20)^10 / 2`.
    - conversion from `q` applies curve of `remapped (1 - 1 / 2x) / 0.999`.
    - conversion from `res` applies curve of _something_.
 - `freq [max=20K]` (postfix of `Hz`) a frequency value between 0 and `[max]`.
    - conversion from `lin` applies power curve of `max^(remapped x)`.
    - conversion from `note` converts to note frequency where A5 is 440Hz.
 - `note`: a MIDI note value
    - conversion from `freq` converts to note where A5 is 440Hz.
 - `db` (postfix of `dB`) a measure of relative amplitude.
    - conversion from `lin` applies log curve of `20 * log10(max(0.00001, (remapped x)*2))`.
 - `q` (postfix of `q`) a resonance amount [0..infinity] for a filter.
    - conversion from `lin` applies curve of `1 / (-2(remapped x) * 0.999 + 2)`.
    - conversion from `res` applies curve of _something_.
 - `res` (postfix of `r`) a resonance range [0..1] for a filter.
    - conversion from `lin` applies curve of _something_.
    - conversion from `q` applies curve of _something_.
 - `seconds` (postfix of `m`) a measure of time in seconds
    - conversion from `beats` uses current BPM.
 - `beats` (postfix of `b`) a measure of time in beats
    - conversion from `seconds` uses current BPM.

There are also various 'form aliases':

 - `basic` = `lin 0, 1`
 - `wave` = `lin -1, 1`

## Controls

Controls are presented to the script as one or more variables. The variable syntax for a control is:

```
name:type.prop
```

The `prop` is optional, and defaults to `value`. `type` can be any one of `label`, `value`, `toggle`, `graph`, `scope`, `keyboard`, `roll`, or `plug`. `name` is optional and defaults to `""`.

Each of the types are documented below:

### Label

A label to display a value. Display is in the format `Name: [formatted value]`. Only property is `value` (`num [basic]`), formatted value is based on the form of `value`.

### Value

A knob or slider, based on the dimensions of the control. Only property is `value` (`num [basic]`).

### Toggle

A toggle button. Only property is `value` (`num [basic]`), equal to 0 when off, 1 when on. Setting to 0 turns off, else turns on.

### Graph

A linear graph editor, often used for editing envelopes. Has several properties:

 - `marker` (`num [basic]`) - the marker section that the graph playback should currently be in. Playback will either pause or loop when reaching the end of the section, until the section is changed.
 - `speed` (`num [basic]`) - the speed of playback. Can be set negatively to go backwards.
 - `value` (`num [basic]`) - the value at the current playback position, active when not finished.

### Scope

A scope for displaying output values. Only property is `value`, ( `num [wave]`)

### Keyboard

A keyboard for displaying notes and playing things. Only property is `value` (`midi`).

### Roll

A piano roll for editing notes. Has several properties:

 - `speed` (`num [basic]`) - the speed of playback. Can be set negatively to go backwards.
 - `value` (`midi`) - the note event stream.

### Plug

A plug for connecting a wire. Only property is `value`, of any type.

### Example

Let's create a sine wave keyboard with a volume knob.

```
:plug = sineWave(:keys) * Volume:value
```
