1. #include "hometheaterfacade.h"

1. HomeTheaterFacade::HomeTheaterFacade(Amplifier *amp,Tuner *tuner,DvdPlayer *dvd,
1.                                      CdPlayer *cd,Projector *projector,TheaterLights *lights,
1.                                      Screen *screen,PopcornPopper *popper)
1. {
1.     this->amp = amp;
1.     this->tuner = tuner;
1.     this->dvd = dvd;
1.     this->cd = cd;
1.     this->projector = projector;
1.     this->screen = screen;
1.     this->lights = lights;
1.     this->popper = popper;
1. }

1. void HomeTheaterFacade::watchMovie(QString movie) {
1.     cout << "Get ready to watch a movie..." << endl;
1.     popper->on();
1.     popper->pop();
1.     lights->dim(10);
1.     screen->down();
1.     projector->on();
1.     projector->wideScreenMode();
1.     amp->on();
1.     amp->setDvd(dvd);
1.     amp->setSurroundSound();
1.     amp->setVolume(5);
1.     dvd->on();
1.     dvd->play(movie);
1. }
