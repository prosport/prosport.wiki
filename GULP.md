Установка и настройка GULP

Данным коммитом добавил компилятор CSS и JS. Это GULP. Чтобы все заработало на сервере должны быть:
* node.js
* npm

После того, как все установлено переходим сюда \repo\prosport\libraries\gulp\ и устанавливаем все модули:
`npm install`
`npm install -g gulp`

Далее нужно открыть файл gulpfile.js и поправить пути в конфиге:

`var config = {`

    `inputCSS: '../../public/stylesheets/styles.less',`
    `outputCSS: '../../public/stylesheets/',`

    `inputJS: [`
        `'../../public/javascripts/jquery-1.11.2.min.js',`
        `'../../public/javascripts/jquery.flexslider-min.js',`
        `'../../public/javascripts/scripts.js'`
    `],`
    `outputJS: '../../public/javascripts/'`

`};`

Пробуем собрать проект:

`# All`
`build all`

`# CSS Only`
`build css`

`# JS Only`
`build js`

`# Or`
`gulp --gulpfile gulpfile.js js css`

Результатом выполнения будут файлы scripts.compiled.js в каталоге javascripts и styles.compiled.css в stylesheets соответственно.

Корректировка шаблона

Ранее в шаблоне CSS и JS подключались следующим образом:

<link rel="stylesheet" type="text/css" href="stylesheets/styles.compiled.css" charset="UTF-8"/>   
<script type="text/javascript" src="javascripts/jquery-1.11.2.min.js" charset="UTF-8"></script>
<script type="text/javascript" src="javascripts/jquery.flexslider-min.js" charset="UTF-8"></script>
<script type="text/javascript" src="javascripts/scripts.js" charset="UTF-8"></script>
теперь достаточно подключать только 2 файла:

<link rel="stylesheet" type="text/css" href="stylesheets/styles.compiled.css" charset="UTF-8"/>   
<script type="text/javascript" src="javascripts/scripts.compiled.js" charset="UTF-8"></script>
Как сделать белый фон и серое || оранжевое меню

Белый фон для сайта - класс white для body. Пример:

<body class="white">
Для меню используем классы orange или gray. Например:

<nav class="orange">
<nav class="gray">
Класс active теперь нужно ставить не на ссылку, а на тег li:

<nav class="orange">
    <ul>
        <li>
            <a href="#">
                <span class="text-wrapper">
                    Главная
                    <span class="border-bottom"></span>
                </span>
            </a>
        </li>
        <li class="active"> <!-- <<< Active point -->
            <a href="#">
                <span class="text-wrapper">
                    Прайс-Лист
                    <span class="border-bottom"></span>
                </span>
            </a>
<!-- ... -->
То же самое правило действует и для вложенных меню.

Ссылки

http://show.vyushin.ru/prosport/FRONT-4/orangemenu/
http://show.vyushin.ru/prosport/FRONT-4/graymenu/