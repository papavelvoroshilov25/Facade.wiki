1. #include "theaterlights.h"

1. TheaterLights::TheaterLights(QString description)
1. {
1.     this->description = description;
1. }

1. void TheaterLights::on() {
1.     cout << description.toStdString() << " on" << endl;
1. }

1. void TheaterLights::off() {
1.     cout << description.toStdString() << " off" << endl;
1. }

1. void TheaterLights::dim(int level) {
1.     cout << description.toStdString() << " dimming to " << level  << "%" << endl;
1. }

1. QString TheaterLights::toString() {
1.     return description;
1. }