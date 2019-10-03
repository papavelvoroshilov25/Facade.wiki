1. #include "screen.h"

1. Screen::Screen(QString description)
1. {
1.     this->description = description;
1. }

1. void Screen::up() {
1.     cout << description.toStdString() << " going up" << endl;
1. }

1. void Screen::down() {
1.     cout << description.toStdString() << " going down" << endl;
1. }


1. QString Screen::toString() {
1.     return description;
1. }

