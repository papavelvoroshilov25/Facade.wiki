1. #ifndef TUNER_H
1. #define TUNER_H
1. #include <QString>
1. #include <iostream>
1. #include "amplifier.h"

1. using namespace std;

1. class Tuner
1. {
1. private:
1.     QString description;
1.     Amplifier *amplifier;
1.     double frequency;
1. public:
1.     Tuner(QString description, Amplifier *amplifier);
1.     void on();
1.     void off();
1.     void setFrequency(double frequency);
1.     void setAm();
1.     void setFm();
1.     QString toString();
1. };

1. #endif // TUNER_H