# HMC-to-MIDI

## `hmc_to_midi.py`

Converts `.HMC` song files into `.mid` files that play in any MIDI karaoke player.

**Folders (default)**

- Input: `/storage/emulated/0/Download/output_folder`
- Output: `/storage/emulated/0/Download/output_to_midi`

**Features**

- Extracts the embedded Standard MIDI data from each `.HMC`.
- **Lyric spacing:** lyric events in these files are syllables, not whole words.
  The script reads the full lyric text stored in the same file and puts spaces
  only between words, so you get `put on the red light` and `Roxanne` instead
  of `put on the re d light` and `Ro xanne`. If the lyric text cannot be found,
  it falls back to one space per event and prints a `[WARN]`.
- **Stable melody instrument:** if the melody channel switches instrument in the
  middle of a song it is kept on its first
  instrument. Other channels are not touched.
- Writes `lyrics_debug.txt` to the output folder, showing the which is useful for bug reports.

- SO HOW DO I PUT A FOLDER TO WORK FOR EXTRACTING FOR A PORTS?

- FIRST CREATE (output_folder) and if you have HMC files, move them to (output_folder) : and follow a path like this:/storage/emulated/0/Download/output_folder

then just do this again or not, even if you are using Python apps then when you run it it will automatically come out of (output_to_midi) and extract them: /storage/emulated/0/Download/output_to_midi
