```c
#include <stdio.h>
#include <stdlib.h>
#include <locale.h>

/*
 * Шаг 4: Функция заполнения динамического массива с консоли
 * (аналог шага 2 лабораторной 13)
 */
double* full_elements(double *ptr_array, int size) {
    double temp;
    for (int i = 0; i < size; i++) {
        printf("a[%d] = ", i + 1);
        scanf("%lf", &temp);
        ptr_array[i] = temp;   // доступ по индексу, как в теории
    }
    return ptr_array;
}

/*
 * Шаг 5: Преобразование элементов (Вариант 6 — изменить знак каждого элемента)
 * и формирование нового динамического массива
 */
double* calc_elements(double *ptr_array, int size) {
    double *new_array = (double*)malloc(size * sizeof(double));
    if (new_array == NULL) {
        puts("error");
        return NULL;
    }

    for (int i = 0; i < size; i++) {
        // Вариант 6: изменить знак каждого элемента
        new_array[i] = -ptr_array[i];
    }
    return new_array;
}

/*
 * Шаг 6: Функция печати элементов динамического массива
 */
int put_elements(double *ptr_array, int size) {
    for (int i = 0; i < size; i++) {
        printf("%.2lf ", ptr_array[i]);
    }
    printf("\n");
    return 0;
}

/*
 * Шаг 9: Функция из ДЗ к лаб. 13
 * Считает количество чётных и положительных элементов и их отношение.
 * Адаптирована под динамический массив double (с проверкой через приведение к int).
 */
void hw_lab13(double *ptr_array, int size) {
    double e = 0; // Четные
    double p = 0; // Положительные

    for (int i = 0; i < size; i++) {
        if ((int)ptr_array[i] % 2 == 0) {
            e++;
        }
        if (ptr_array[i] > 0) {
            p++;
        }
    }

    printf("\n--- Результаты ДЗ лаб. 13 ---\n");
    printf("Четных: %.0f\n", e);
    printf("Положительных: %.0f\n", p);

    if (p > 0) {
        printf("Отношение: %.2f\n", e / p);
    } else {
        printf("Положительных нет.\n");
    }
}

int main() {
    setlocale(LC_ALL, "RUS");

    /* Шаг 1: Объявите указатель на одномерный динамический массив */
    double *ptr_array = NULL;

    /* Шаг 2: Организуйте ввод размера массива с клавиатуры */
    int size;
    printf("Введите размер массива: ");
    if (scanf("%d", &size) != 1 || size <= 0) {
        puts("error");
        return -1;
    }

    /* Шаг 3: Выделите память под массив с помощью malloc */
    ptr_array = (double*)malloc(size * sizeof(double));
    if (ptr_array == NULL) {
        puts("error");
        return -1;
    }

    /* Шаг 4: Заполните массив значениями */
    full_elements(ptr_array, size);

    /* Шаг 5: Выполните преобразование и сформируйте новый массив */
    double *new_array = calc_elements(ptr_array, size);
    if (new_array == NULL) {
        free(ptr_array);
        return -1;
    }

    /* Шаг 6: Выведите массив до и после преобразования */
    printf("\nИсходный массив: ");
    put_elements(ptr_array, size);

    printf("Преобразованный массив: ");
    put_elements(new_array, size);

    /* Шаг 9: Включите функцию из ДЗ к лаб. 13 */
    hw_lab13(ptr_array, size);

    /* Шаг 10: Удалите динамические массивы с помощью free() */
    free(ptr_array);
    free(new_array);

    return 0;
}
```
