1. #ifndef HOMETHEATERFACADE_H
1. #define HOMETHEATERFACADE_H
1. #include <QString>
1. #include <iostream>
1. #include "amplifier.h"
1. #include "tuner.h"
1. #include "dvdplayer.h"
1. #include "cdplayer.h"
1. #include "projector.h"
1. #include "screen.h"
1. #include "popcornpopper.h"
1. #include "theaterlights.h"

1. using namespace std;

1. class HomeTheaterFacade
1. {
1. private:
1.     Amplifier *amp;
1.     Tuner *tuner;
1.     DvdPlayer *dvd;
1.     CdPlayer *cd;
1.     Projector *projector;
1.     TheaterLights *lights;
1.     Screen *screen;
1.     PopcornPopper *popper;
1. public:
1.     HomeTheaterFacade(Amplifier*,Tuner*,DvdPlayer*,CdPlayer*,Projector*,TheaterLights*,Screen*,PopcornPopper*);
1.     void watchMovie(QString movie);
1.     void endMovie();
1.     void listenToCd(QString cdTitle);
1.     void endCd();
1.     void listenToRadio(double frequency);
1.     void endRadio();
1. };

1. #endif // HOMETHEATERFACADE_H

## Пояснение 
 ![image](https://github.com/papavelvoroshilov25/Facade/blob/master/HomeTheaterFacade.JPG)
 ![image](https://github.com/papavelvoroshilov25/Facade/blob/master/HomeTheaterFacade(2).JPG)
