1. #include "cdplayer.h"

1. CdPlayer::CdPlayer(QString description, Amplifier *amplifier)
1. {
1.     this->description = description;
1.     this->amplifier = amplifier;
1. }

1. void CdPlayer::on() {
1.     cout << description.toStdString() << " on" << endl;
1. }

1. void CdPlayer::off() {
1.     cout << description.toStdString() << " off" << endl;
1. }

1. void CdPlayer::eject() {
1.     title = nullptr;
1.     cout << description.toStdString() << " eject" << endl;
1. }

1. void CdPlayer::play(QString title) {
1.     this->title = title;
1.     currentTrack = 0;
1.     cout << description.toStdString() << " playing \"" << title.toStdString() << "\"" << endl;
1. }

1. void CdPlayer::play(int track) {
1.     if (title == nullptr) {
1.         cout << description.toStdString() <<  "can't play track " << currentTrack << ", no cd inserted" << endl;
1.     }
1.     else {
1.         currentTrack = track;
1.         cout << description.toStdString() << " playing track " << currentTrack << endl;
1.     }
1. }

1. void CdPlayer::stop() {
1.     currentTrack = 0;
1.     cout << description.toStdString() << " stopped" << endl;
1. }

1. void CdPlayer::pause() {
1.     cout << description.toStdString() << " paused \"" << title.toStdString() << "\"" << endl;
1. }

1. QString CdPlayer::toString() {
1.     return description;
1. }