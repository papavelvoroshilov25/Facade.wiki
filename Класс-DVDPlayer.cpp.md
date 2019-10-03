1. #include "dvdplayer.h"

1. DvdPlayer::DvdPlayer(QString description, Amplifier *amplifier)
1. {
1.     this->description = description;
1.     this->amplifier = amplifier;
1. }

1. void DvdPlayer::on() {
1.     cout << description.toStdString() << " on" << endl;
1. }

1. void DvdPlayer::off() {
1.     cout << description.toStdString() << " off" << endl;
1. }

1. void DvdPlayer::eject() {
1.     movie = nullptr;
1.     cout << description.toStdString() << " eject" << endl;
1. }

1. void DvdPlayer::play(QString movie) {
1.     this->movie = movie;
1.     currentTrack = 0;
1.     cout << description.toStdString() << " playing \"" << movie.toStdString() << "\"" << endl;
1. }

1. void DvdPlayer::play(int track) {
1.     if (movie == nullptr) {
1.         cout << description.toStdString() << " can't play track " + track << " no dvd inserted" << endl;
1.     }
1.     else {
1.         currentTrack = track;
1.         cout << description.toStdString() << " playing track " + currentTrack << " of \"" + movie.toStdString() << "\"" << endl;
1.     }
1. }

1. void DvdPlayer::stop() {
1.     currentTrack = 0;
1.     cout << description.toStdString() << " stopped \"" + movie.toStdString() << "\"" << endl;
1. }

1. void DvdPlayer::pause() {
1.     cout << description.toStdString() << " paused \"" + movie.toStdString() << "\"" << endl;
1. }

1. void DvdPlayer::setTwoChannelAudio() {
1.     cout << description.toStdString() << " set two channel audio" << endl;
1. }

1. void DvdPlayer::setSurroundAudio() {
1.     cout << description.toStdString() << " set surround audio" << endl;
1. }

1. QString DvdPlayer::toString() {
1.     return description;
1. }
