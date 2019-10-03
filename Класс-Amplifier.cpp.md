1. #include "amplifier.h"

1. Amplifier::Amplifier(QString description)
1. {
1.     this->description = description;
1. }

1. void Amplifier::on() {
1.     cout << description.toStdString() << " on" << endl;
1. }

1. void Amplifier::off() {
1.     cout << description.toStdString() << " off" << endl;
1. }

1. void Amplifier::setStereoSound() {
1.     cout << description.toStdString() + " stereo mode on" << endl;
1. }

1. void Amplifier::setSurroundSound() {
1.     cout << description.toStdString() << " surround sound on (5 speakers, 1 subwoofer)" << endl;
1. }

1. void Amplifier::setVolume(int level) {
1.     cout << description.toStdString() << " setting volume to " << level << endl;
1. }

1. void Amplifier::setTuner(Tuner *tuner) {
1.     cout << description.toStdString() << " setting tuner to " << dvd << endl;
1.     this->tuner = tuner;
1. }

1. void Amplifier::setDvd(DvdPlayer *dvd) {
1.     cout << description.toStdString() << " setting DVD player to " << dvd << endl;
1.     this->dvd = dvd;
1. }

1. void Amplifier::setCd(CdPlayer *cd) {
1.     cout << description.toStdString() << " setting CD player to " << cd << endl;
1.     this->cd = cd;
1. }

1. QString Amplifier::toString() {
1.     return description;
1. }
