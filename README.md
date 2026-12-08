# Сложно сосредоточиться — No Focus

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

![Tests](https://github.com/murik92/slozhno-sosredotochitsya-fd/actions/workflows/tests.yml/badge.svg)

## О проекте

«Сложно сосредоточиться» — адаптивный информационный
сайт о концентрации внимания, причинах её снижения
и способах повышения продуктивности.

Проект выполнен в рамках третьего спринта курса
«Фулстек-разработчик» от Яндекс Практикума.

Основная цель проекта — освоение адаптивной вёрстки,
CSS-переменных и реализации нескольких цветовых тем.

## Функциональность

- Адаптивная вёрстка от 375 до 1440 px.
- Светлая и тёмная цветовые темы.
- Автоматический выбор темы на основе настроек системы.
- Сохранение выбранной темы при перезагрузке страницы.
- Адаптивная галерея изображений.
- Плавное изменение размера крупных заголовков.
- Интерактивные состояния кнопок и ссылок.
- Отложенная загрузка изображений.
- Поддержка навигации с клавиатуры.

## Использованные технологии

- HTML5 — семантическая разметка.
- CSS3 — оформление и адаптивность.
- CSS Grid Layout.
- Flexbox.
- CSS Custom Properties.
- Media Queries.
- Функция clamp().
- Псевдоклассы и псевдоэлементы.
- Методология БЭМ.
- Git и GitHub.
- GitHub Actions.
- Figma.

Переключение цветовых тем работает с помощью
JavaScript-скрипта, предоставленного Яндекс Практикумом.

## Адаптивность

Вёрстка реализована по принципу Mobile First.

| Устройство | Разрешение макета |
| --- | --- |
| Смартфон | 375 × 668 px |
| Планшет | 768 × 1024 px |
| Компьютер | 1024 × 768 px |

## Структура проекта

```text
slozhno-sosredotochitsya-fd/
├── .github/
│   └── workflows/
│       └── tests.yml
├── fonts/
│   └── fonts.css
├── images/
├── scripts/
│   └── script.js
├── styles/
│   ├── globals.css
│   ├── variables.css
│   ├── style.css
│   ├── dark.css
│   └── light.css
├── index.html
└── README.md
```

## Локальный запуск

Клонировать репозиторий:

```bash
git clone https://github.com/murik92/slozhno-sosredotochitsya-fd.git
```

Перейти в папку проекта:

```bash
cd slozhno-sosredotochitsya-fd
```

Открыть проект в Visual Studio Code:

```bash
code .
```

Запустить файл index.html с помощью Live Server.

## Проверка качества

- Валидация HTML — успешно.
- Валидация CSS — успешно.
- Сравнение вёрстки с макетами Figma.
- Проверка адаптивности.
- Автоматическое тестирование GitHub Actions.

## Ссылки

- [Репозиторий проекта](https://github.com/murik92/slozhno-sosredotochitsya-fd)
- [Результаты автотестов](https://github.com/murik92/slozhno-sosredotochitsya-fd/actions)
- [Посмотреть работающий сайт](https://murik92.github.io/slozhno-sosredotochitsya-fd/)



## Демонстрация проекта

### Цветовые темы

| Тёмная тема — Неон | Светлая тема — День |
| :---: | :---: |
| ![Тёмная тема](screenshots/desktop-dark.png) | ![Светлая тема](screenshots/desktop-light.png) |

### Адаптивная вёрстка

| Смартфон — 375 px | Планшет — 768 px |
| :---: | :---: |
| ![Мобильная версия](screenshots/mobile-dark.png) | ![Планшетная версия](screenshots/tablet-dark.png) |


---

Учебный проект — 2026  
Яндекс Практикум