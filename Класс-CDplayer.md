1. #ifndef CDPLAYER_H
1. #define CDPLAYER_H
1. #include <QString>
1. #include <iostream>
1. #include "amplifier.h"

1. using namespace std;

1. class CdPlayer
1. {
1. private:
1.     QString description;
1.     int currentTrack;
1.     Amplifier *amplifier;
1.     QString title;
1. public:
1.     CdPlayer(QString description, Amplifier *amplifier);
1.     void on();
1.     void off();
1.     void eject();
1.     void play(QString title);
1.     void play(int track);
1.     void stop();
1.     void pause();
1.     QString toString();
1. };

1. #endif // CDPLAYER_H