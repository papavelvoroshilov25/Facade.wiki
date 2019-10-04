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


1. void HomeTheaterFacade::endMovie() {
1.     cout << "Shutting movie theater down..." << endl;
1.     popper->off();
1.     lights->on();
1.     screen->up();
1.     projector->off();
1.     amp->off();
1.     dvd->stop();
1.     dvd->eject();
1.     dvd->off();
1. }

1. void HomeTheaterFacade::listenToCd(QString cdTitle) {
1.     cout << "Get ready for an audiopile experence..." << endl;
1.     lights->on();
1.     amp->on();
1.     amp->setVolume(5);
1.     amp->setCd(cd);
1.     amp->setStereoSound();
1.     cd->on();
1.     cd->play(cdTitle);
1. }

1. void HomeTheaterFacade::endCd() {
1.     cout << "Shutting down cd->.." << endl;
1.     amp->off();
1.     amp->setCd(cd);
1.     cd->eject();
1.     cd->off();
1. }

1. void HomeTheaterFacade::listenToRadio(double frequency) {
1.     cout << "Tuning in the airwaves..." << endl;
1.     tuner->on();
1.     tuner->setFrequency(frequency);
1.     amp->on();
1.     amp->setVolume(5);
1.     amp->setTuner(tuner);
1. }

1. void HomeTheaterFacade::endRadio() {
1.     cout << "Shutting down the tuner->.." << endl;
1.     tuner->off();
1.     amp->off();
1. }
## Пояснение
Метод **watchMovie ** выполняет те же операции, которые ранее выполнялись нами вручную. Обратите внимание: выполнение каждой операции делегируется 
