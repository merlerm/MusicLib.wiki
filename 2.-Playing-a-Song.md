# How to play a song
The most important function in the library is the function:
```C
void playSong(const Note_t *song, const Note_config_t *config, const uint_fast16_t repetition)
``` 
This will take three parameters, the song itself, defined as an array of [notes](https://github.com/Merlo17/MusicLib/wiki/Song-Structure) (check out the linked page to find out how a note is defined), and a second array of [configuration values](https://github.com/Merlo17/MusicLib/wiki/Configuration), used to control additional parameters such as tempo and volume.

The third parameter is for song repetition: it's the number of times the song will actually play/loop. If equals to 0, the song will just loop indefinitely.

Once you have your two arrays done and ready, simply call the function in your main code and listen to the wonderful buzzer sing!