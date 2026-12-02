```mermaid
flowchart TD
    Start([Начало]) --> Input[/Ввод числа X/]
    Input --> Cond{X > 0?}
    Cond -- Да --> Print1[/Вывод: Положительное/]
    Cond -- Нет --> Print2[/Вывод: Неположительное/]
    Print1 --> End([Конец])
    Print2 --> End
```
