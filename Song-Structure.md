# Creating a Song
In our musicLib a song is defined as an array of notes, so you'll need to get familiar with the structure of a note to create your own songs. 
We define a note as a structure: 
```C
typedef struct Note {
    Frequency_t frequency;
    float tempo;
} Note_t; 
```
where [Frequency_t](## Frequency) is another custom structure defining the specific frequency the buzzer has to pulse at to play that note and the [tempo](## Tempo) is a multiplier value to identify how long the note should play for.

## Frequency
```C
typedef struct Frequency {
    uint_fast16_t clock;
    uint_fast16_t divider;
} Frequency_t;
```
This structure serves to identify a specific frequency to play as a note for the Buzzer. 
### Predefined Constants
We have a set of predefined constants you can use, spanning from DO2/C2 to SI6/B6. Every constant uses the same naming convention: NOTE_NAME (in call caps, you can use both the DO-RE-MI or A-B-C notation), followed by f (for flat), s (for sharp) or nothing for the regular note. The predefined frequencies are tuned with A-440.
### Custom Notes
If you instead want to define your own custom notes/frequencies, here is how you use the two fields in the struct:
#### Clock
Clock is the field where you need to place the actual frequency value for the note. You can calculate this value by taking the main clock frequency (3 MHz) and dividing it by the corresponding note's frequency value (which you can find [here](https://en.wikipedia.org/wiki/Piano_key_frequencies). 
Note that by default, the notes are shifted up by an octave: for example, to calculate **C4**'s value you first need to get **C5**'s frequency (523.2511) and divide 3.000.000 (3 MHz) by this value. The result (approximately 5733) is the value you need to insert to play a **C4** (again, because it's shifted by an octave).
#### Divider
If you want to, you can use TI's DriverLib clock dividers in this field to modify the main clock's running frequency. Of course, the value you use to calculate the frequencies as described in the previous paragraph also changes.
