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

Every song must be terminated with a special note, `{ END, 0 }`, to signal the library where the song ends and (eventually) where it needs to loop. 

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

## Tempo
The tempo field in the note is a multiplier that describes how long the note itself is, based around a quarter. The multiplier will then be multiplied with the main song tempo to get the actual timer value for the single note.

For example, a quarter note will be `{ NOTE, 1 }`, while an eighth note will be `{ NOTE, 0.5 }`. Any value between 0 and 8 is fine, but please do not go above 8 (or DOUBLE), or things might break at slow tempos. 
The library also has a set of predefined values you can use to have more readable code and to write songs easier:
### Table of Predefined Note Tempo Constants

| Tempo           | Multiplier |
| --------------  | ---------- |
| QUARTER         | 1          |
| HALF            | 2          |
| WHOLE           | 4          |
| DOUBLE          | 8          |
| EIGHTH          | 0.5        |
| SIXTEENTH       | 0.25       |
| THIRTYSECOND    | 0.125      |
| QUARTER_DOT     | 1.5        |
| HALF_DOT        | 3          |
| WHOLE_DOT       | 6          |
| EIGHTH_DOT      | 0.75       |
| SIXTEENTH_DOT   | 0.375      |
| THIRTYSECOND_DOT| 0.1875     |
| QUARTER_DOT_DOT | 1.75       |
| HALF_DOT_DOT    | 3.5        |
| EIGHTH_DOT_DOT  | 0.875      |

### Table of Predefined Note Frequency Constants
Assume the divider field always equals to `TIMER_A_CLOCKSOURCE_DIVIDER_1`

| Note        | Clock |
| ----------- | ----- |
| PAUSE       | 0     |
| END         | 1     |
| Range 2     |       |
| DO2         | 22934 |
| DOs2        | 21646 |
| RE2         | 20431 |
| REs2        | 19285 |
| MI2         | 18202 |
| FA2         | 17181 |
| FAs2        | 16216 |
| SOL2        | 15306 |
| SOLs2       | 14447 |
| LA2         | 13636 |
| LAs2        | 12871 |
| SI2         | 12148 |
| Range 3     |       |
| DO3         | 11466 |
| DOs3        | 10823 |
| RE3         | 10215 |
| REs3        | 9642  |
| MI3         | 9101  |
| FA3         | 8590  |
| FAs3        | 8108  |
| SOL3        | 7653  |
| SOLs3       | 7223  |
| LA3         | 6818  |
| LAs3        | 6435  |
| SI3         | 6074  |
| Range 4     |       |
| DO4         | 5733  |
| DOs4        | 5412  |
| RE4         | 5107  |
| REs4        | 4821  |
| MI4         | 4550  |
| FA4         | 4295  |
| FAs4        | 4054  |
| SOL4        | 3826  |
| SOLs4       | 3611  |
| LA4         | 3409  |
| LAs4        | 3217  |
| SI4         | 3037  |
| Range 5     |       |
| DO5         | 2866  |
| DOs5        | 2705  |
| RE5         | 2553  |
| REs5        | 2410  |
| MI5         | 2275  |
| FA5         | 2147  |
| FAs5        | 2027  |
| SOL5        | 1913  |
| SOLs5       | 1825  |
| LA5         | 1704  |
| LAs5        | 1608  |
| SI5         | 1518  |
| Range 6     |       |
| DO6         | 1433  |
| DOs6        | 1352  |
| RE6         | 1276  |
| REs6        | 1205  |
| MI6         | 1137  |
| FA6         | 1073  |
| FAs6        | 1013  |
| SOL6        | 956   |
| SOLs6       | 902   |
| LA6         | 852   |
| LAs6        | 804   |
| SI6         | 759   |