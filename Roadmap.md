## Next release

The road map for the next version (expected to be v0.80) are:
- [x] Running smoothly the first filter ([decrackling](https://github.com/wrey75/WaveCleaner/blob/master/src/main/java/com/oxande/wavecleaner/filters/DecrackleFilter.java))
- [x] Adding the controller (see "Controller capabilities" below)
- [ ] Move the working files in the user's directory ([#2](/wrey75/WaveCleaner/issues/2)).

This version is expected to be very incomplete but a good base for future developments. Not usable because some very basic feature will missing like saving the corrected sound. The version 0.80 is typically a demo (or a proof of concept).

## Future releases

Find [here](/wrey75/WaveCleaner/releases) the past releases.

- v0.80 (expected Nov. 2017): not usable but sufficient to check the proof of concept.
- v0.90 (expected Jan. 2018): including only the decrackling filter but with the capability to change the size of the window. Save the filtered sound.
- v1.00 (expected March 2018): Adding basic tracks capabilities for saving each track on a separated file.

## Features for long-term versions

If you want features, do not hesitate to open an issue. I will add to the list below.

Here are expected: 
- [ ] Direct recording from the software (without the requirement of an external record).
- [ ] A original recording can be divided by tracks (see "Tracks capabilities" below).
- [ ] Adding denoising filtering (based on FFT)
- [ ] Undersampling to save CPU on entry-level machines.
- [ ] Save the final file (applying filters).

### Controller capabilities (link to the controller filter)
- [x] Having a button to switch on and switch off each implemented filters.
- [ ] Switching between the filtered sound and the original sound.
- [ ] Having the monaural original sound in the left speaker and the monaural filtered one in the right speaker.
- [ ] Listening the difference betwen the filtered and the original sound.
- [ ] Adjusting the volume (amplication) of the output signal to normalize and use the full range of the soundcard.

### Tracks capabilities
- [ ] Selecting the tracks automatically.
- [ ] Adjusting the selection manually for (fade in/fade out adjustment).
- [ ] Setting the name of the track.
- [ ] Applying filters by "track" rather than globally.

## Filters
- [x] Decrakling filter
- [ ] Denoising filters (applying FFT "stamp" on the full recording).
- [ ] Declicking filter.
- [ ] [High-pass](https://en.wikipedia.org/wiki/High-pass_filter) filter.
- [ ] [Low-pass](https://en.wikipedia.org/wiki/Low-pass_filter) filter.
- [ ] [Equalization](https://en.wikipedia.org/wiki/Equalization_(audio)).


