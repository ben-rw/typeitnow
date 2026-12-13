# typeitnow

![Gameplay demo](demo.gif)

typeitnow is a HIGH-PRESSURE terminal-based game inspired by Bop It.
As the player, you're tasked with typing in the words presented
to you before the timer runs out.
It has multiple difficulties, and can be played for fun
or to practice touch-typing.
The initial idea was to have the player press a single key,
which is more similar to Bop It.
That idea was more fun to implement, but less fun to play(to me).
Maybe I'll add it back as an option. Hope you have fun! :)

## How It Works

- Audio: MIDI events are processed individually and played through FluidSynth, allowing playback tempo to increase without altering pitch.
- Concurrency: Music playback runs on a separate thread, allowing MIDI events to be processed continuously while the main thread waits for keyboard input.
- Difficulty scaling: Each correct answer increases playback speed by 0.75% and reduces the input time limit by 50 milliseconds, from 6 seconds at the start down to a floor of 1.5 seconds.
- Word Selection: Separate short, medium, and long word lists come from [first20hours/google-10000-english](https://github.com/first20hours/google-10000-english). The list used in each game is determined by the difficulty chosen by the player. Individual words are chosen randomly from the corresponding list.
- Asset management: The soundfont is downloaded on first launch and stored in an OS-specific cache directory, avoiding repeated downloads.
- Distribution: Packaged using Hatch and distributed through PyPI. After installing, it can be launched with the `typeitnow` CLI command.

## OS

typeitnow works on Linux and Windows. On Mac, there may be an SSL
license issue. For me, this was resolved by installing python with
the installer provided by [python.org](python.org), and afterwards
navigating to `/Applications/Python 3.x/` then double-clicking
`Install Certificates.command`.

Tested on Arch Linux, Windows 11, and MacOS Ventura.

## Installation

1. FluidSynth (2.0.0 or later) is required. You can find instructions on how
to install it here: [FluidSynth Download](https://github.com/FluidSynth/fluidsynth/wiki/Download)
2. Install typeitnow with pip.

    ```sh
    pip install typeitnow
    ```

3. Run typeitnow in your terminal. It will automatically download `typeitnow/undertale.sf2`
to your user cache directory, which varies by OS. You can find the exact
directory in the [platformdirs documentation](https://pypi.org/project/platformdirs/),
just in case you want to delete it later.

    ```sh
    typeitnow
    ```

## TODO

- add high score tracking
- re-implement single-key mode
