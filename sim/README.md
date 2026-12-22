# Як я перевірив далекомір

## Digital

Я запустив тести в Digital/

[Gate.dig](Gate.dig) – перевірив усі 4 комбінації ECHO і CLK.

![Схема Gate у Digital](Gate.svg)

[Range.dig](Range.dig) – перевірив рахунок від 000 до 399, переноси, фіксацію показів і скидання.

![Схема Range у Digital](Range.svg)


## Falstad

У [Falstad](https://www.falstad.com/circuit/circuitjs.html) я відкрив File → Import From Text і вставив текст із файлу. Живлення виставив на 5 В.

[U1.txt](U1.txt) – з R1 = 1 МОм, R2 = 100 кОм і C1 = 2,2 мкФ я отримав період **1,83 с**.

![U1 у Falstad](U1.png)

[U2.txt](U2.txt) – з R3 = 10 кОм і C3 = 2,2 нФ я отримав імпульс TRIG **24,2 мкс**.

![U2 у Falstad](U2.png)

Я з’єднав два NE555. На кожен спад сигналу U1 таймер U2 видав один імпульс TRIG. Між запусками пройшло **1,83 с**.

![Два NE555 разом у Falstad](Start.png)

[U3.txt](U3.txt) – з R4 = 2,2 кОм, R5 = 4,7 кОм і C4 = 4,7 нФ я виставив RV1 на 3,04 кОм і отримав такт **58 мкс**.

![U3 у Falstad](U3.png)
