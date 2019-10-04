Класс PopcornPopper используется для того, чтобы включить аппарат для попкорна, запустить приготовление попкорна.
***

1. #ifndef POPCORNPOPPER_H
1. #define POPCORNPOPPER_H
1. #include <QString>
1. #include <iostream>

1. using namespace std;

1. class PopcornPopper
1. {
1. private:
1.     QString description;
1. public:
1.     PopcornPopper(QString description);
1.     void on();
1.     void off();
1.     void pop();
1.     QString toString();
1. };

1. #endif // POPCORNPOPPER_H