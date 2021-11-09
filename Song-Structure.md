# Creating a Song
In our musicLib a song is defined as an array of notes, so you'll need to get familiar with the structure of a note to create your own songs. 
We define a note as a structure: 
`typedef struct Note {\n
    Frequency_t frequency;\n
    float tempo;\n
} Note_t;`,
where [Frequency_t](## Frequency) is another custom structure defining the specific frequency the buzzer has to pulse at to play that note and the [tempo](## Tempo) is a multiplier value to identify how long the note should play for.

## Frequency
`typedef struct Frequency {
    uint_fast16_t clock;
    uint_fast16_t divider;
} Frequency_t;`
This structure serves to identify a specific frequency to play as a note for the Buzzer. We have a set of predefined constants you can use, spanning from DO2/C2 to SI6/B6. Every constant uses the same naming convention: NOTE_NAME (in call caps, you can use both the DO-RE-MI or A-B-C notation), followed by 
