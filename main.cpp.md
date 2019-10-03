1. #include <QCoreApplication>
1. #include "amplifier.h"
1. #include "tuner.h"
1. #include "projector.h"
1. #include "theaterlights.h"
1. #include "screen.h"
1. #include "popcornpopper.h"
1. #include "hometheaterfacade.h"

1. int main(int argc, char *argv[])
1. {
1.     QCoreApplication a(argc, argv);

1.     Amplifier *amp = new Amplifier("Top-O-Line Amplifier");
1.     Tuner *tuner = new Tuner("Top-O-Line AM/FM Tuner", amp);
1.     DvdPlayer *dvd = new DvdPlayer("Top-O-Line DVD Player", amp);
1.     CdPlayer *cd = new CdPlayer("Top-O-Line CD Player", amp);
1.     Projector *projector = new Projector("Top-O-Line Projector", dvd);
1.     TheaterLights *lights = new TheaterLights("Theater Ceiling Lights");
1.     Screen *screen = new Screen("Theater Screen");
1.     PopcornPopper *popper = new PopcornPopper("Popcorn Popper");

1.     HomeTheaterFacade *homeTheater =
1.             new HomeTheaterFacade(amp, tuner, dvd, cd,
1.                     projector, lights, screen, popper);

1.     homeTheater->watchMovie("Raiders of the Lost Ark");
1.     homeTheater->endMovie();

1.     return a.exec();
1. }
