# melodyline-songs

The songs [melodyline](https://github.com/gilrvrv-design/melodyline) learned from and was
measured on, kept here for a while so that its training can be repeated. The files are
other people's work, gathered from the web and from public data sets; they keep their own
terms and are not covered by melodyline's licence.

- `labelled/`: every song learned from, as notes with the melody marked. One `.npz` a
  file of the training data: `ids`, `kinds` and `bar` (beats in a bar) a song; `first`,
  where each song's notes start; `notes`, each [start, duration, pitch, velocity, player]
  in beats; `melody`, 1, 0 or -1 (not known) a note. `d14_*` are the real versions, `d10_*`
  the many-part pieces, `d9_*` band songs.
- `files/`: the MIDI and score files as they were fetched, a folder a source:
  `final` and `over` (the test sets), `real` (other versions of known songs), `m101`,
  `more`, `lakh` (band songs), `cmu`, `bench` (POP909 and others), `clas`, `lied`, `luc`,
  `blind`, `fresh`.
- `lists/`: the hand-made inputs of the training scripts: the art songs picked
  (`lied-pick.txt`), where each popular song's melody is known from (`m101-src.json`), the
  PDMX scores chosen (`pdmx*`), the second test set's pieces kept (`second-exam-ok*.txt`)
  and the Hub duets as notes with the melody marked (`hub.npz`).

- `tests/`: the independent test sets, as lists and answers only. Their MIDI files are in
  the [Lakh MIDI data set](https://colinraffel.com/projects/lmd/) (`lmd_full`), each named
  by its MD5 sum, and are not copied here.
  - `random/songs.csv`: 300 songs with a singer drawn at random, with the track and channel
    that sing.
  - `hymns/files.csv`: 130 files of 19 hymn tunes.
  - `classical/files.csv`: 516 files in which a theme of the Musical Theme Dataset (Zalkow
    et al. 2020, CC BY 4.0) was found; `classical/answers.json.gz`: for each file the theme
    and the judged places (onsets in quarter notes, pitch classes, whether each was found).

  **Please keep the test sets out of training and tuning.** The rules they were made by and
  every system's scores on them are in melodyline's `benchmark/independent/`.

How they were fetched, labelled and used is in melodyline's `training/README.md`.
