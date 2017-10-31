## Philosophy

Audio filters (basically the abstract class `AudioFilter`) is the base of the
audio processing. The main difference between Gtk Wave Cleaner or Audacity is
the sound processing.

The main programs are "nonlinear" because of the editing capabilities. This
is not convenient for applying filters because it is (usually) not real-time
or the algorithms have to be changed to accomodate nonlinear real-time
editors like video editing software.

WaveCleaner is using cascading filters. We push the sound to the first filter,
then the filtered sound is delivered to the second filter and so on. The
last filter delivers the sound (this is the preamplifier filter) to the
speakers.

The preamplifier is the last audio filter in the chain. Its role is to do
some mixes before delivering the final sound. The controller has 2
inputs: the last filter of the chain and the original audio stream. The user
can switch from the original audio to the filtered one in real time. This is
the way to control the filtering is done in a good manner.

In addition, the controller has user facilities:
- there is a volume knob (to amplify the signal if too low),
- selecting the input (original versus filtered),
- having filtered audio on the left channel and original one on the right channel,
- some other filtering depending of the capability of the controller.

Note the preamplifier can be just a "switch" between original and filtered.
Volume can be done in a dedicated filter placed after the controller but for
preamplifier contains both for performance.

## Disable filters

The filters are applied in order. This order is hard-coded. But every filter can
be switched off. In this case, the input is directly send to the output with
no change.

The method `setEnabled()` is part of the `AudioFilter` abstract class. This
class is an extension of the `UGen` class from the Minim library. When the last
filtered samples have been played, the raw input of the previous filter is
sent to the next filter.

This avoid the "unpatching" which is not easy to deal with (the pactching is
a very useful facility offered by the Minim library).

## Synchronicity of the filtered and original audio

Because of the multiple inputs conception of the Minim library, the two
inputs are always synchronized by conception. We just need 2 different 
`AudioStream`s. 

## Caching

I don't know why, but UGen is a very basic design: it reads one sample and
write one sample. A sample can be MONO or STEREO (or even more).

Our filtering is more complex: for decrackling, we nee a window of several
samples then, we output them when they are all processed.

This is why the `AudioFilter` is based on array of data rather than unique
samples. The samples comes from the audio stream, is processed and transmitted
to the next filter.

We have a limitation: we must generate _strictly_ the same number of samples 
we consume. This is necessary to ensure the two sources coming to the
preamplifier are synchronized.

This is why the caching is used to speed up the processing. The cache is
read through the `getSamples()` method which accept 2 parameters: the number
of samples to read and consume and the number of samples to read-ahead.

The number of samples "read ahead" (used as the second parameter) means 
the samples kept in the cache. They  will be read again the next 
time the `getSamples()` is called.

This "read-ahead" is very useful for some filters working with "ahead" data.
For example, the decrackling use a window of `n` samples but we need twice the
width `w` for the previous samples and the next samples of sound. 

The "read-ahead" becomes necessary for synchronizing synchronizing because the
outputted buffer is exactly the number of samples consumed (because the
ahead is read but not consumed).

## Real-time

Because the output is 48kHz sampling, we *only* process 48000 samples (96000
because of the STEREO) per second. The filtering chain has to have a faster
speed. On an average CPU, it is not very hard to achieve.

In case the CPU is not enough powerful, we could adapt the wave sampling
and getting lower sampling rate: like 24kHz or even 12kHz. We absolutely need
a division by 2 due to the window used for FFT.

In the case the CPU is not so powerful, we need 2 basic filters (in fact
`UGen` because buffering has to be ignored): one to convert the original
sampling rate to a lower one and a second one to go back at 48kHz (because
sound cards are not conceived for 24kHz playing).

The undersampling and the oversampling is very easy to obtain: just need to
create an average. Not the best way to do but sufficient for testing. Note
this under/over-sampling will be necessary for 192kHz sounds.

## Recording

When the filters are fine-grained adjusted, the recording will "silently" read
at the maximum speed the audio stream, applying the filter at the maximum of
quality and rendering a new sound file uncompressed having the same file name
than the source but with the string ".final" added because the extension.

## Tracks

Due to the nature of tracks, the filtering can be different for each track.
This capability is not part of the current development but should be easy
to implement: we just need to save the parameters for each track.

# Some notes

## Sound selection

The selection of a track can ONLY starts and stops at the zero point peak value.

For the start point, the first point is the minimal positive value following
a negative value on the wave form.

For the end point, the first point is the less negative value following a positive value.

This rule preserves the audio waveform logic and avoid any "clics" when 
playing the sound. We only use the "original" wave to select the start and
the end because the filtered value should be very near of the original
point when the wave cross the zero-point.

