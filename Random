
import random


def read_int(prompt, minimum=None):
    while True:
        try:
            value = int(input(prompt))
            if minimum is not None and value < minimum:
                print(f"Введите число не меньше {minimum}.")
                continue
            return value
        except ValueError:
            print("Ошибка: введите целое число.")


def generate_number():
    print("\nГенерация случайного числа")
    start = read_int("От: ")
    end = read_int("До: ")

    if start > end:
        start, end = end, start

    print("Результат:", random.randint(start, end))


def generate_unique_numbers():
    print("\nУникальные случайные числа")
    start = read_int("Минимум: ")
    end = read_int("Максимум: ")

    if start > end:
        start, end = end, start

    amount = read_int("Количество: ", 1)
    available = end - start + 1

    if amount > available:
        print(f"Максимум уникальных чисел: {available}")
        return

    print("Результат:", *random.sample(
        range(start, end + 1), amount
    ))


def shuffle_items():
    print("\nПеремешивание списка")
    text = input("Введите элементы через запятую: ")
    items = [x.strip() for x in text.split(",") if x.strip()]

    if len(items) < 2:
        print("Нужно минимум два элемента.")
        return

    random.shuffle(items)
    print("Результат:", ", ".join(items))


def main():
    print("=" * 38)
    print("     ГЕНЕРАТОР СЛУЧАЙНЫХ ЧИСЕЛ")
    print("             LEXA TEAM")
    print("=" * 38)

    while True:
        print("\n1 — Случайное число")
        print("2 — Уникальные числа")
        print("3 — Перемешать список")
        print("0 — Выход")

        choice = input("\nВаш выбор: ").strip()

        try:
            if choice == "1":
                generate_number()
            elif choice == "2":
                generate_unique_numbers()
            elif choice == "3":
                shuffle_items()
            elif choice == "0":
                print("До встречи!")
                break
            else:
                print("Неизвестная команда.")
        except (EOFError, KeyboardInterrupt):
            print("\nПрограмма завершена.")
            break


if __name__ == "__main__":
    main()
