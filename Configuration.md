# Advanced Song Configuration
```C
typedef struct Note_config {
    uint_fast16_t index;
    uint_fast16_t tempo;
    float volume;
} Note_config_t;
```

This structure is used in an array to specify additional configuration for a song. At each note in the song **you can manually change the global song tempo** (how fast every note will go) **and the song's volume.** Once set, the configuration will stay the same until the next note index you are including in the configuration array.

You'll always need to have **at least two elements** in the array: 
* the one for the first note, that indicates how the song should start playing (for example `{ 1, 1000, 20 }` ).
* a special `{ END_CONFIG, 0, 0 }` element to mark the end of the array.

For example, take this configuration array:
```C
[ { 1, 1000, 30 }, { 20, 500, 10 }, { END_CONFIG, 0, 0 } ]
```
This means the song will start at note 1 with a tempo of 1000 and a volume of 30, then change at note 20 to a tempo of 500 and a volume of 10 and stay with this setting until the end of the song or a loop, in which case it will start with the note 1 configuration again.

## Tempo Values
The tempo value for a song can go anywhere from 1 (fastest) to TEMPO_UPPERBOUND (8191), to avoid overflow. Tempo numbers above the bound **might break with very long notes** (for example, every value above 2<sup>13</sup> (8192) will break DOUBLE (8) notes, every value above 2<sup>14</sup> (16384) will break WHOLE (4) notes and so on. Keep this in mind if you wish to have tempos slower than the provided upper bound.

You can also use a set of predefined tempo values, if you so wish:

### Predefined Tempo Values
| Tempo            | Value       |
| ---------------- | ----------- |
| TEMPO_UPPERBOUND | 8191        |
| ULTRA_SLOW       | 8000        |
| VERY_SLOW        | 7000        |
| SLOW             | 6000        |
| MEDIUM           | 5000        |
| FAST             | 4000        |
| VERY_FAST        | 3000        |
| ULTRA_FAST       | 2000        |
| SUPERSONIC       | 1000        |

## Volume Values
Volume values go on a float scale from 0.0f to FORTISSIMO (50.0f). The scale could theoretically go up to 100.0f, but due to some strange behavior we recommend not going above 50.0f. 

You can also use a set of predefined volume values, if you so wish:
### Predefined Volume Values
| Volume           | Value       |
| ---------------- | ----------- |
| PIANISSIMO       | 1.0f        | 
| PIANO            | 2.0f        |
| MODERATO         | 4.0f        |
| FORTE            | 17.5f       |
| FORTISSIMO       | 30.0f       |