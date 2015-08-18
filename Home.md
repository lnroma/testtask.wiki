И так тестовое задание, представлен прототип приложения рисующего геометрические фигуры на холсте...

1. Роботоспособнь, прилагаю скрины 
![](http://ibin.co/2CVFtVbowmRm)  ![](http://ibin.co/2CVF6ljPbhfG) ![](http://ibin.co/2CVFJI8Xt5Kc) ![](http://ibin.co/2CVG3SweQmV0)
2. Архитектура за основу взят паттерн mvc.
3. добавление новой фигуры
- Создаём класс и в папке Shapes/Blokc/Shapes и наследуем класс Shapes_Block_Shapes_Abstract
- Переопределяем метод setFigure()

2. Задание
_____________
тут несколько вариантов, либо всё хранить в одной таблице.
Или же более гибкий вариант применить 3-ю нормальную форму хранения данных.
т.е.
1 - я таблица содержит id сущности и име книги
| id_entity | bock_name |
2 - я таблица будет содержать bock_id и Автора книги и block_id связан внешним ключом с id_entity книги
| id_entity | bock_id | autor_name | autor_lastname |
3 - ю таблицу получим при joint-е двух представленных выше.
| id_entity | bock_name | autor_name | autor_lastname |


3. задача
______________
 `select 'data'.'type' as 'type', 'data'.'value' as 'value' from 'data' group by 'type'  order by 'date' desc`

Пришлось удалить коссые ковычки

