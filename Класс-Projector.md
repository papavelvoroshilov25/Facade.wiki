Класс Projector предназначен для включения проектора, cвязать вход проектора с выходом DVD, Включить полноэкранный режим на проекторе.
***

1. #ifndef PROJECTOR_H
1. #define PROJECTOR_H
1. #include <QString>
1. #include <iostream>
1. #include "dvdplayer.h"

1. using namespace std;

1. class Projector
1. {
1. private:
1.     QString description;
1.     DvdPlayer *dvdPlayer;
1. public:
1.     Projector(QString description, DvdPlayer *dvdPlayer);
1.     void on();
1.     void off();
1.     void wideScreenMode();
1.     void tvMode();
1.     QString toString();
1. };

1. #endif // PROJECTOR_H