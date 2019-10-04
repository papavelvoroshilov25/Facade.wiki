Класс DVDPlayer используется для включения DVD-проигрывателя, воспроизведения на DVD-проигрывателе.

***

1. #ifndef DVDPLAYER_H
1. #define DVDPLAYER_H
1. #include <QString>
1. #include <iostream>
1. #include "amplifier.h"

1. using namespace std;

1. class DvdPlayer
1. {
1. private:
1.     QString description;
1.     int currentTrack;
1.     Amplifier *amplifier;
1.     QString movie;
1. public:
1.     DvdPlayer(QString description, Amplifier *amplifier);
1.     void on();
1.     void off();
1.     void eject();
1.     void play(QString movie);
1.     void play(int track);
1.     void stop();
1.     void pause();
1.     void setTwoChannelAudio();
1.     void setSurroundAudio();
1.     QString toString();
1. };

1. #endif // DVDPLAYER_H
***
