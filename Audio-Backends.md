Axiom has a flexible audio backend system, allowing the implementation of a wide array of backends such as DAW plugins.

Internally in Axiom, there are one or more "runtimes". A runtime is responsible for taking in the audio graph and providing functions to generate samples and access control values. There is always a single runtime for the main ('root' surface), and then possibly other runtimes for open modules. An audio backend only has access to the main runtime.

The primary way of communicating with a runtime is through "portals" - these are values that the runtime internally reads to or writes from. Axiom provides a proxy for interfacing with runtime portals, in order to provide useful common behavior and a stable interface. This is the only way for an audio backend to interact with the runtime.

A runtime's configuration refers to which portals it has setup - for example, a default configuration might have one input MIDI portal, and one output audio portal. Configurations are flexible through the editor (so you must account for them changing!) but an audio backend can provide a default configuration, for when a new project is created.

Axiom internally assumes there are two threads: a UI thread and an audio thread. Configuration/runtime changes always happen on the UI thread, and Axiom will block generation on the audio thread while this is happening. The audio backend is responsible for actually managing these threads.

Audio backends are responsible for starting the rest of Axiom. This means they must open the main window (or start it in a window provided by a host), and provide a handle to an audio backend object. This object must extend the following class:

```cpp
class AudioBackend {
public:
    // Accessors for audio inputs and outputs
    // Note: the pointer returned is always valid as long as the portal ID is, however the target pointer
    // may change at any time from the UI thread.
    NumValue **getAudioPortal(size_t portalId);
    MidiValue **getMidiPortal(size_t portalId);

    // Queues a MIDI event to be input in a certain number of samples time. Should be called from the audio thread.
    void queueMidiEvent(size_t inSamples, size_t inputId, MidiEvent event);

    // Signals that you're about to start a batch of `generate` calls. The value returned signals the max number of
    // samples (i.e `generate` calls) until you should call `beginGenerate` again. This is used, for example, for
    // the internal queuing of MIDI events. Should be called from the audio thread.
    size_t beginGenerate();

    // Simulates the internal graph once. Inputs will be read as per their state before this call, and outputs will be
    // written to. Should be called from the audio thread. This call may block if the runtime is being rebuilt.
    void generate();

    // To be implemented by the audio backend, called from the UI thread when the IO configuration changes.
    // Note that this is not always called when the runtime is rebuilt, only if the rebuild results in a change in
    // configuration. Calls to `generate` will block while this method runs.
    virtual void handleConfigurationChange(AudioConfiguration newConfiguration) = 0;

    // To be implemented by the audio backend, called from the UI thread when a new project is created to setup
    // a default configuration. `handleConfigurationChange` will still be called after the runtime is built for the
    // first time. The default implementation of this provides a configuration with one MIDI input and one audio
    // output.
    virtual AudioConfiguration createDefaultConfiguration();
}
```