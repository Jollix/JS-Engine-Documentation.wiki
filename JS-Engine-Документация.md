Документация рассматривает движок на состояние 25.05.2015 на примере проекта Anycash.
Сорс лежит в `/frontend/` (далее `<source_path>`) итог генерации попадает в `/run/compiled/` (далее `<compiled_path>`).

##1. Генерация
Файл: `/frontend/frontGenerator.py`

Суть работы движка - генерация итоговых .js и .css файлов используемых в проекте (также возможна генерация .html данный функционал используется при необходимости разместить статический html не имеющий отношения к движку. Например - кастомный банер).

###1.1 Scope
Под Scope в рамках движка подразумевается отдельный набор файлов, в данном случае наборов 3:
* js
* css
* html

Все Scope имеют одинаковый базовый функционал, существует 1 исключение для html - о нем ниже.
Scope читает свой конфиг-файл сверху вниз, слева на право, при этом выполняет все попавшиеся директивы, остальное записывает в буфер как есть.

###1.2 Директивы, переменные и комментарии
Директивы начинаются с символа `#` и длятся до конца строки. При этом если генератор не сможет разобрать директиву - содержимое будет записано as is.
* `# write <path>` - Записывает содержимое буфера в `<compile_path>/<path>.<Scope>` Важно заметить - расширение файла НЕ является частью `<path>`
* `#def <varname> <value>` - Обьявляет переменную со значением value. Переменные живут до конца генерации Scope, или пока не будут переписаны. Ниже, в пункте 1.3 описаны глобальные, доступные во всех Scope переменные.
* `#include <path>` - Дописать содержимое файла `<source_path>/libs/<Scope>/<path>.<Scope>`. При этом подключаемый файл также будет обработан генератором. Важно заметить, html - единственный Scope позволяющий подключать один и тот-же файл несколько раз, все остальные Scope проигнорирую повторное подключение файла.
* `#include <path> <json-list>` - Аналог обычного include, однако со списком передаваемых параметров. Список должен быть валидным json-list.
* `#import <path>` - Суть как и у include, однако import принимает адрес папки. Все файлы с расширением Scope в этой папке будут подключены. Порядок при этом будет произвольный.

Переменные имеют синтаксис `%<varname>` или `%<varname>;` их можно использовать в произвольном месте в сорс-файлах.
Комментарием является последовательность `//-` и все что дальше до конца строки. Такие комментарии НЕ ПОПАДАЮТ В БУФЕР - т.е. в финальном файле они вырезаны.

Пример:
> Файл config.js

    #def x 12
    #def str Hello, world!
    
    console.log('Start');
    
    var test = %x + 1;
    console.log(test);
    #include dir/a
    console.log(test);
    #import dir
    console.log(test);
    
    console.log('End');
    #write compiled

> Файл libs/js/dir/a.js

    test += 2;

> Файл libs/js/dir/b.js

    test += 4;
    console.log(%str);

Выполняем compiled.js:

    Start
    13
    15
    Hello, world!
    19
    End

Стоит заметить что libs/js/dir/a.js не был подключен директивой `# import` т.к. в рамках этого Scope его уже поключали

###1.3 settings.cfg
Файл обязательный. В данном файле можно обьявить глобальные, доступные из всех Scope переменные (с помощью конструкции `#def`). В наших проектах этот файл содержит базовый путь и настройки ролей.
Важно! в проектах этот файл добавлен в .gitignore - таким образом серверная сборка использует свой settings.cfg

###1.4 config.<Scope>
C этого файла начинается генерация. Сам генератор использует ТОЛЬКО `settings.cfg` и файлы `config.<Scope>`. Все остальные файлы нужно подключать.

## Структура
Стандартная структура проекта выражена следующим деревом:

    [libs]
        [js]
            [engine] //- Базовый иструментарий двигла
                [cr]
                [model] //- Описание моделей (Классы)
                [worker]
                [wrap]
                engine_init.js //- содержит инструкции по сборке базовой части engine (доступной всем)
                engine_extend.js //- то-же самое для закрытой части (менеджер и старше)
                
            [jollix] //- Готовые, реализованиые экземпляры(engine/model/*), используемые во всех проектах
                [basic] //- Экземпляры базовые
                [extend] //- Экземпляры административные
                
            [project] //- Экземпляры уникальные для текущего проекта
                [basic]
                [extend]
                
            [sidelibs] //- сторонние библиотеки
            
        [css]
        [html]
        
    frontGenerator.py //- Генератор
    version
    settings.cfg
    config.js
    config.css
    config.html
    

## Последовательность действий JS при первичной загрузке (можно смотреть в config.js):
* engine/engine_init - инициализируем двигло - здесь создаются базовые функции, модели(но не экземпляры) и обработчики
* sidelibs - добавляем сторонние библиотеки
* далее добавляем обьекты
* jollix/basic/conf
* project/basic/conf
* jollix/basic/parse
* project/basic/parse
* jollix/basic/protocol
* project/basic/protocol
* jollix/basic/svg
* project/basic/svg
* jollix/basic/log
* project/basic/log
* jollix/basic/subprogram
* project/basic/subprogram
* jollix/basic/storage
* project/basic/storage
* jollix/basic/layer
* project/basic/layer
* jollix/basic/validator
* project/basic/validator
* jollix/basic/adapter
* project/basic/adapter
* jollix/basic/view
* project/basic/view
* jollix/basic/pop
* project/basic/pop
* jollix/basic/processor
* project/basic/processor
* jollix/basic/event
* project/basic/event
* jollix/basic/scenario
* project/basic/scenario
* стартуем логику - это происходит в jollix/scenario/localization, затем этот сценарий запускает project/scenario/page
* project/scenario/page использует обьявленный функционал по своему усмотрению.

Фактически Началом обработок можно считать project/scenario/page - именно отсюда все начинается, любое дальнейшее поведение инициировано этим файлом если не в полной мере, то косвено.
