Markdown files - файлы формата `.md`

| Basics |  |
| -- | -- |
| `# h1`  | h1 |
| `## h2` | h2 |
| ... | ... |
| `---` | line |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `~~strike~~` | ~~strike~~ |
| `- item` / `* item ` / `1. item ` | unordered/ordered lists |

| Links |  |
| -- | -- |
| `[link name](link)` | [link name](link) |
| `![alt text](path_to_image.png)` | ![alt text](путь_к_картинке.png) |

Path (in wiki) to image (in project)
```md
![alt](https://raw.githubusercontent.com/krisstianef/<project>/<branch>/path/to/image.png)
```

| Badges - генерируют на сайте [Shields.io](https://shields.io/). |  |
| -- | -- |
| `![Python Version](https://img.shields.io/badge/Python-3.12-blue)` | ![Python Version](https://img.shields.io/badge/Python-3.12-blue) |
| `![License](https://img.shields.io/badge/License-MIT-green)` | ![License](https://img.shields.io/badge/License-MIT-green) |
| `![Status](https://img.shields.io/badge/Status-Completed-brightgreen)` | ![Status](https://img.shields.io/badge/Status-Completed-brightgreen) |

| Maths |  |
| -- | -- |
| `$x^2$` | Inline math $x^2$ |
| `$$  $$` | Math block |

*В VS Code предварительный просмотр с помощью **KaTeX**.*


- [Table of Contents](#table-of-contents)
- [Code](#code)
- [Tables](#tables)
- [Check lists](#check-lists)
- [Alerts](#alerts)
- [Spoilers](#spoilers)
- [HTML](#html)
- [Klickboards](#klickboards)
- [Footnotes](#footnotes)
- [Enter](#enter)
- [Emoji](#emoji)


## Table of Contents

*Правило: ссылка пишется строчными буквами, пробелы заменяются на дефисы `-`.*

```markdown
## Содержание
- [Содержание](#содержание)
- [About](#about)
- [Technology \& Structure](#technology--structure)
- [Design](#design)

## About
text

## Technology & Structure
text

## Design
text
```

## Code

````markdown
```python
def hello():
    print("Привет, мир!")
```
````

## Tables
```markdown
| Кнопка | Действие |
| :--- | :--- |
| Старт | Начинает игру |
| Рестарт | Перезапускает игру |
```
*Выравнивания: `:---` влево, `---:` вправо, `:---:` центр.*

## Check lists
```markdown
- [x] Сделать дизайн
- [x] Написать код
- [ ] Добавить новые звуки
```

- [x] Сделать дизайн
- [x] Написать код
- [ ] Добавить новые звуки

## Alerts 

Синтаксис: `> [!TYPE]`

| Quotes |  |
| -- | -- |
| `> quotation` |  |
| `> [!NOTE]` |  |
| `> [!TIP]` |  |
| `> [!IMPORTANT]` |  |
| `> [!WARNING]` |  |
| `> [!CAUTION]` |  |

> [!NOTE]
> Полезная информация, которую стоит запомнить.

> [!TIP]
> Совет, как сделать что-то быстрее или лучше.

> [!IMPORTANT]
> Важная информация, без которой ничего не заработает.

> [!WARNING]
> Предупреждение о возможных ошибках или потере данных.

> [!CAUTION]
> Предупреждение о критических рисках (например, удаление базы данных).


> [!NOTE]
> Полезная информация, которую стоит запомнить.

## Spoilers

```markdown
<details>
  <summary> ... </summary>
  ...
</details>
```

<details>
  <summary> ... </summary>
  ...
</details>

## HTML
Стандартный Markdown не умеет выравнивать текст по центру. Но так как Markdown понимает HTML, мы можем использовать тег `<div>`.

```html
<div align="center">
  <img src="" width="400" alt="">
  <h1>Title</h1>
  <p>Description</p>
</div>
```

## Klickboards
тег `<kbd>`

```markdown
<kbd>Ctrl</kbd> + <kbd>C</kbd>  
<kbd>Space</kbd>
```
<kbd>Ctrl</kbd> + <kbd>C</kbd>  
<kbd>Space</kbd>

## Footnotes

```markdown
Этот алгоритм был придуман давно [^1].

[^1]: Подробнее об алгоритме можно почитать в книге "Такая-то", страница 42.
```

*(Внизу страницы автоматически появится аккуратный список сносок).*

## Enter
- **два пробела** в конце строки
- тег `<br>`:

```markdown
Первая строка текста.<br>
Вторая строка текста.
```

## Emoji

*   `:rocket:` 🚀
*   `:cat:` 🐱
*   `:star:` ⭐
*   `:warning:` ⚠️
*   `:white_check_mark:` ✅ 

*(Полный список можно найти по запросу "GitHub Emoji Cheat Sheet").*