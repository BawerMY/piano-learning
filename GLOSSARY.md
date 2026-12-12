# Piano Learning

A practice app for a beginner learning piano on a keyboard without MIDI: it listens to the keyboard's audio, works out which notes were played, and guides the player through songs.

## Language

### Audio

**Line-in**:
The audio signal from the keyboard's PHONES/OUTPUT socket arriving at the PC. The app's only source of truth about what the player played.
_Avoid_: Mic, input

**Key Profile**:
A saved recording of how each of the keyboard's 61 keys sounds with one keyboard voice, used to recognise notes.
_Avoid_: Calibration, templates

**Expected-notes boost**:
An optional setting that lets the detector accept the notes the current Step expects on weaker evidence.
_Avoid_: Verification mode, trick

**Monitoring**:
Playing the line-in back through the PC so the player hears their own keyboard, which goes silent once the cable is plugged in.
_Avoid_: Passthrough, echo

### Songs

**Song**:
A piece of music the player practises, loaded from a MIDI file (built-in or uploaded).
_Avoid_: Track (a MIDI file's internal track is a Part), tune

**Part**:
One voice of a Song, such as the right hand, left hand or bass, as stored in the MIDI file.
_Avoid_: Track, channel, hand

**Accompaniment**:
The Parts the player is not playing, voiced by the app through the PC (or left silent).
_Avoid_: Backing track, autoplay

### Practice

**Step**:
A moment in a Song where one or more of the player's notes start together; a single note or a chord.
_Avoid_: Event, beat, chord (a Step may be one note)

**Wrong key**:
A key the player sounds that the current Step does not contain.
_Avoid_: Miss (a Miss is an expected note not played), error

**Wait mode**:
A practice mode where the Song stops at each Step until the player plays it.
_Avoid_: Learn mode, step mode

**Play-along**:
A practice mode where the Song keeps its tempo and the player is scored on playing each Step on time.
_Avoid_: Performance mode, real-time mode

**Listen**:
A practice mode where the app plays every Part, including the player's, so they can hear the Song.
_Avoid_: Demo, preview

**Session**:
One continuous attempt at a Song in one practice mode, from start to stop.
_Avoid_: Run, attempt, take

**Miss**:
An expected note of a Step that the player did not play (play-along) or that took too long.
_Avoid_: Wrong key, error
