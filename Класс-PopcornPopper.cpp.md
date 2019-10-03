1. #include "popcornpopper.h"

1. PopcornPopper::PopcornPopper(QString description)
1. {
1.     this->description = description;
1. }

1. void PopcornPopper::on() {
1.     cout << description.toStdString() << " on" << endl;
1. }

1. void PopcornPopper::off() {
1. cout << description.toStdString() << " off" << endl;
1.     }

1. void PopcornPopper::pop() {
1.     cout << description.toStdString() << " popping popcorn!" << endl;
1. }

1. QString PopcornPopper::toString() {
1.     return description;
1. }
