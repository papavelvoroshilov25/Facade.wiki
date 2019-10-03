1. #ifndef THEATERLIGHTS_H
1. #define THEATERLIGHTS_H
1. #include <QString>
1. #include <iostream>

1. using namespace std;

1. class TheaterLights
1. {
1. private:
1.     QString description;
1. public:
1.     TheaterLights(QString description);
1.     void on();
1.     void off();
1.     void dim(int level);
1.     QString toString();
1. };

1. #endif // THEATERLIGHTS_H
