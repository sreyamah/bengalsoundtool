# The Travelling Archive: an instrument

An instrument for chopping, sequencing and re-aging field recordings from Bengal. Recordings are cut into pads, arranged on a 16-step sequencer, and run through one shared bus of vinyl crackle, reverb, tape wobble and low-pass warmth, then bounced to MP3 or WAV.

**No audio is included in this repository.** The instrument runs entirely in the browser: you load your own copies of the recordings and nothing you load is uploaded anywhere. The ten album tracks are available from [Sublime Frequencies](https://sublime-frequencies.bandcamp.com/album/the-travelling-archive-folk-music-from-bengal) and [The Travelling Archive](https://www.thetravellingarchive.org/home/). Any other audio file you choose appears as an extra track.

## How to use it

1. Choose your audio files. Recognised filenames are placed in their named slots; anything else becomes its own track.
2. Select a track and drag across the waveform to mark a chop. Add it to the pad bank (16 pads). Every pad keeps its source track and timestamps.
3. Click steps under each pad to build a sequence, then play. Loop is optional.
4. Shape the shared "world" with the reverb, crackle, tape wobble and low-pass sliders.
5. Record, play, stop, and download the result as MP3, WAV or the browser's original format.

## Project description

My interest in hauntology is a question about place rather than time. Derrida (1993) named the spectral persistence of the past, and Mark Fisher (2014) gave it its cultural and sonic form: the mourning of futures promised and never arrived. I want to ask what haunts when the loss is not a cancelled future but a place never permitted to be whole. The Bengal I am working with is not the territory divided by partition. It is a Bengal imagined beyond partition, beyond the limits set by prejudice and politics, and I have come to think it can only be built from within, through sight and sound.

The project exists in two folds. The sound is derived from The Travelling Archive, co-created in 2003 by the Bengali singer and writer Moushumi Bhowmik and the sound recordist Sukanta Majumdar from their own field recordings, recordings made by others, and older archival material. I have added four recordings from my own findings. The archive is largely traditional folk music that travels across religion and does not belong to a single house of philosophy. Baul song, which appears in it, is syncretic by nature, meshing several regional philosophies and faiths without resolving them into one. Alongside it I have included adivasi music, such as the flute music of the Mro, which is often marginalized when "Bengal" is imagined as a single voice. Including it is, for me, a claim about who belongs.

Using the vocabulary of hauntology, I built the recordings into a bank that works as an instrument. Each sound can be chopped, sequenced, and run through a shared bus of crackle, reverb, and tape wobble. The common decay lets unrelated voices age into one room. From this bank I generated 100 variations, each a different stack of tracks laid over one another.

The visual fold is drawn from videos I have catalogued because they felt haunted to me: off-kilter, wobbling shots of everyday life that pierce a veil of unbelonging and longing, and that compose what I think of as Bengal-ness. I have mashed, chopped, and edited them like the sound.

On site, a projector plays this footage on the wall, deliberately out of sync with the ambience. Chion (1994) describes synchresis as the spontaneous binding of sound and image. The work stages that binding as both disrupted and sustained: image and sound drift apart, occasionally agree, and the viewer is pulled between them. This is what I mean by a space of synchretics, a term that draws on syncretism and synchresis alike. Like the Baul tradition, it asks its sources to meet without merging.

Visitors experience the work on a phone and headphones. The phone shuffles through the 100 amalgamated tracks while the visuals accompany it, so the ambience keeps shifting beneath a picture moving on its own clock. Hauntology, here, is not nostalgia for a lost homeland. It is the construction of a space that exists within oneself, assembled from what is heard and seen.

## Credits

- Sound derived from [The Travelling Archive](https://www.thetravellingarchive.org/home/), co-created in 2003 by Moushumi Bhowmik and Sukanta Majumdar. Album released by Sublime Frequencies.
- Audio engine: [Tone.js](https://tonejs.github.io/) (MIT), loaded from a CDN.
- MP3 encoding: [lamejs](https://github.com/zhuker/lamejs) (LGPL-3.0), included unmodified as `lame.min.js`; see `LICENSE-lamejs.txt`. You may replace that file with another build of the library.
