## Next release

The road map for the next version (v1.0) are:
- Running smoothly the first filter ([decrackling](https://github.com/wrey75/WaveCleaner/blob/master/src/main/java/com/oxande/wavecleaner/filters/DecrackleFilter.java))
- Adding the controller (plus one component to drive the controller)
- Move the working files in the user's directory ([#1](/wrey75/WaveCleaner/issues/2)).
- Save the final file (applying filters).

## Features for long-term versions
- Direct recording from the software (without the requirement of an external record).
- A original recording can be divided by tracks (see "Tracks capabilities" below).
- Adding denoising filtering (based on FFT)
- Undersampling to save CPU on entry-level machines.

## Controller capabilities
- Switching between the filtered sound and the original sound.
- Having the monaural original sound in the left speaker and the monaural filtered one in the right speaker.
- Listening the difference betwen the filtered and the original sound.
- Adjusting the volume (amplication) of the output signal to normalize and use the full range of the soundcard.

## Tracks capabilities
- Selecting the tracks automatically.
- Adjusting the selection manually for (fade in/fade out adjustment).
- Setting the name of the track.
- Applying filters by "track" rather than globally.

## Filters to add
- Denoising filters (applying FFT "stamp" on the full recording).
- Declicking filter.
- [High-pass](https://en.wikipedia.org/wiki/High-pass_filter) filter.
- [Low-pass](https://en.wikipedia.org/wiki/Low-pass_filter) filter.
- [Equalization](https://en.wikipedia.org/wiki/Equalization_(audio)).

