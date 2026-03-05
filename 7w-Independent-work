#include <iostream>
#include <string>

int main() {
    setlocale(LC_ALL, "Russian");
    std::string password;
    const std::string correct_password = "12345";

    do {
        std::cout << "[ + ] Введите пароль: ";
        std::cin >> password;

        if (password != correct_password) {
            std::cout << "[ - ] Неверный пароль!" << std::endl;
        }
    } while (password != correct_password);

    std::cout << "[ + ] Добро пожаловать!" << std::endl;

    return 0;
}
