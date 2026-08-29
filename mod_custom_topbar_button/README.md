# Custom Topbar Button Mod для HOI4 1.18+

Этот мод добавляет новую кнопку в топбар (верхнюю панель) игры, которая открывает кастомное меню с информацией и кнопками.

## Структура мода

```
mod_custom_topbar_button/
├── descriptor.mod              # Файл описания мода
├── interface/
│   └── custom_menu.gui         # GUI файл с кнопкой и окном меню
├── localisation/
│   └── custom_menu_l_russian.yml  # Локализация на русском и английском
└── gfx/
    └── interface/
        └── sprite_types/       # Папка для ваших спрайтов (опционально)
```

## Что добавлено

1. **Кнопка в топбаре** - расположена справа, рядом с кнопками армии/флота/авиации
   - Горячая клавиша: F5
   - Использует стандартный спрайт GFX_menu_button (можно заменить на свой)

2. **Кастомное окно меню** содержит:
   - Заголовок окна
   - Текстовое поле для информации
   - 3 настраиваемые кнопки с подписями
   - Кнопку закрытия

## Как настроить под себя

### 1. Изменить позицию кнопки в топбаре
Откройте `interface/custom_menu.gui` и измените координаты:
```gui
buttonType = {
    name = "custom_menu_button"
    position = { x = -160 y = 8 }  # Измените значения X и Y
    ...
}
```

### 2. Изменить текст и локализацию
Откройте `localisation/custom_menu_l_russian.yml` и измените тексты:
```yml
l_russian:
 CUSTOM_MENU_TITLE:0 "Ваш заголовок"
 CUSTOM_MENU_INFO:0 "Ваш текст информации"
 CUSTOM_BUTTON_1:0 "Название кнопки 1"
 ...
```

### 3. Добавить свой спрайт для кнопки
1. Создайте DDS изображение (рекомендуемый размер ~32x32 пикселя)
2. Положите его в `gfx/interface/sprite_types/`
3. Создайте файл `gfx/interface/sprite_types/custom_menu_sprites.txt`:
```sprite
spriteTypes = {
    spriteType = {
        name = "GFX_custom_menu_button"
        textureFile = "gfx/interface/sprite_types/ваше_изображение.dds"
        borderSize = { x=0 y=0 }
        color = { 255 255 255 }
    }
}
```
4. В `interface/custom_menu.gui` замените `quadTextureSprite = "GFX_menu_button"` на `quadTextureSprite = "GFX_custom_menu_button"`

### 4. Настроить кнопки меню
В `interface/custom_menu.gui` вы можете:
- Изменить количество кнопок (скопировать блок buttonType + instantTextBoxType)
- Изменить их позиции (position)
- Изменить размеры окна (size в containerWindowType)

### 5. Добавить функционал кнопкам
Для того чтобы кнопки выполняли действия, нужно добавить скрипты:

**Вариант A: Через on_actions**
Создайте файл `scripting/on_actions/custom_menu_on_actions.txt`:
```
on_startup = {
    on_action_event = custom_menu.1
}
```

**Вариант B: Через console commands**
Можно использовать консольные команды в кнопках через effects

## Важные замечания

- Для работы мода поместите папку `mod_custom_topbar_button` в директорию mods игры HOI4
- Активируйте мод через лаунчер
- Окно меню по умолчанию скрыто - открывается при нажатии на кнопку в топбаре или F5
- Для полноценной функциональности кнопок потребуется добавить scripting (effects, on_actions)

## Совместимость

- Версия игры: Hearts of Iron IV 1.18.*
- Конфликты: Может конфликтовать с модами, изменяющими topbar.gui

## Лицензия

Свободное использование и модификация.
