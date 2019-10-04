Класс Screen реализовываем для того, чтобы опустить экран.
***


1. #ifndef SCREEN_H
1. #define SCREEN_H
1. #include <QString>
1. #include <iostream>

1. using namespace std;

1. class Screen
1. {
1. private:
1.     QString description;
1. public:
1.     Screen(QString description);
1.     void up();
1.     void down();
1.     QString toString();
1. };

1. #endif // SCREEN_H
