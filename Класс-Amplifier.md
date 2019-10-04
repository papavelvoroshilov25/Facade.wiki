Включает на усилителе режим окружающего звука, устанавливают на усилителе среднюю громкость.
1. #ifndef AMPLIFIER_H
1. #define AMPLIFIER_H
1. #include <QString>
1. #include <iostream>

1. #include "tuner.h"
1. #include "dvdplayer.h"
1. #include "cdplayer.h"*/
1. class Tuner;
1. class DvdPlayer;
1. class CdPlayer;

1. using namespace std;

1. class Amplifier
1. {
1. private:
1.     QString description;
1.     Tuner *tuner;
1.     DvdPlayer *dvd;
1.     CdPlayer *cd;
1. public:
1.     Amplifier(QString description);
1.     void on();
1.     void off();
1.     void setStereoSound();
1.     void setSurroundSound();
1.     void setVolume(int level);
1.     void setTuner(Tuner *tuner);
1.     void setDvd(DvdPlayer *dvd);
1.     void setCd(CdPlayer *cd);
1.     QString toString();
1. };

1. #endif // AMPLIFIER_H
