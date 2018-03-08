> This page provides info on a feature that has yet to be implemented. Feel free to provide feedback/opinions :)

Axiom has a powerful concept called "Controllers". These are global nodes (ie nodes that don't exist on a particular surface, and can be connected to anything).

While allowing powerful out-of-band communication, the main power of controllers is in their ability to communicate externally. Specifically, controllers allow reading automation data (recorded from the DAW), or outputting information to the host program. While automation controllers only consist of numeric data, "interface" controllers can output any type of data.

In the context of a demo, interface controllers are particularly useful for syncing things to complex parts of music. For example, feeding the amplitude or FFT of a bass drum into an interface controller, in order to change the intensity of a light. Since MIDI data can be output, it's even possible to control timing/sequencing of animations with the music.

The details and actual interface for controllers has yet to be decided, however when this does occur, MIDI input and audio output will likely become types of controllers. This may also mean it'll be possible to have several MIDI or audio inputs and outputs, which can be useful when using Axiom alongside other synths in a DAW (eg using Axiom as a VST effect, and having an audio and sidechain input).