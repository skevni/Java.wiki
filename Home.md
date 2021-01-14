1. Через foreach нельзя изменять данные массива. Нужен для вывода или просто перебора.
public static void main(String[] args) {
    String[] sm = {"A", "B", "C", "D"};
    for (String o : sm) {
        System.out.print(o + " ");
    }
}
Результат:
A B C D
