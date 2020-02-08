# Цель проекта
DeclarativeTVC создана для упрощения работы с UIKit коллекциями переведя взаимодействие с ними к декларативному виду.
# Как пользоваться 
Рассмотрим создание простой таблицы с использованием DeclarativeTVC. 
## Создание ячеек
Первым делом нужно описать ячейки. Библиотека поддерживает работы со всеми типами ячеек: ячейками созданными в storyboard, созданными с использованием xib и программно созданным ячейками. В одной таблице можно смешивать все эти типы ячеек. Рассмотрим примеры для каждого из этих способов.
###  Stryboard
Ячейка должна быть унаследована от класса UITableViewCell или StoryboardTableViewCell.
```swift
class SimpleCell: UITableViewCell {
    @IBOutlet weak var titleLabel: UILabel!
}
// or
class SimpleCell: StoryboardTableViewCell {
    @IBOutlet weak var titleLabel: UILabel!
}
```
При создании ячейки из сториборда нужно в качестве идентификатора ячейкии в сторибоарде указать названиие класса.
![](https://drive.google.com/file/d/1GA5pCOYH6t3V5OQv-vMjnypLKyNC4a9N/view?usp=sharing)
![](https://drive.google.com/file/d/1IIdIXPlMH7v_Hio8wk5x0Mu4eQvoTNjF/view?usp=sharing)