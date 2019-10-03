1. #include "projector.h"

1. Projector::Projector(QString description, DvdPlayer *dvdPlayer)
1. {
1.     this->description = description;
1.     this->dvdPlayer = dvdPlayer;
1. }

1. void Projector::on() {
1.     cout << description.toStdString() << " on" << endl;
1. }

1. void Projector::off() {
1.     cout << description.toStdString() << " off" << endl;
1. }

1. void Projector::wideScreenMode() {
1.     cout << description.toStdString() << " in widescreen mode (16x9 aspect ratio)" << endl;
1. }

1. void Projector::tvMode() {
1.     cout << description.toStdString() << " in tv mode (4x3 aspect ratio)" << endl;
1. }

1. QString Projector::toString() {
1.     return description;
1. }