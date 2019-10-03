1. #include "tuner.h"

1. Tuner::Tuner(QString description, Amplifier *amplifier)
1. {
1.     this->description = description;
1. }

1. void Tuner::on() {
1.     cout << description.toStdString() << " on" << endl;
1. }

1. void Tuner::off() {
1.     cout << description.toStdString() << " off" << endl;
1. }

1. void Tuner::setFrequency(double frequency) {
1.     cout << description.toStdString() << " setting frequency to " << frequency << endl;
1.     this->frequency = frequency;
1. }

1. void Tuner::setAm() {
1.     cout << description.toStdString() << " setting AM mode" << endl;
1. }

1. void Tuner::setFm() {
1.     cout << description.toStdString() << " setting FM mode" <<endl;
1. }

1. QString Tuner::toString() {
1.     return description;
1. }
