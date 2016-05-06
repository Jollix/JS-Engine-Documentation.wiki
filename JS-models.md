Модели - аналог классов плюс некоторая стандартизация.
Модели имнованы.
Большинство рабочих экземпляров моделей доступны по адресу

    window[model][name]
    
Примеры:

    window.PROTOCOL.api
    window.PROCESSOR.dynamicLink
    window.VIEW.gallery

Рабочие экзкмпляры - не обязательно инстансы своих моделей - это может быть обьект-результат создания экземпляра, например window.VIEW.gallery - конструктор вьюшки, а window.EVENT.scroll - очередь задач (изменяемая) для отрабатывания при скролле.


## adapter
    new eAdapter(<name>, {
        processor: function(<self>, <node>) {},
        selector: <css-selector>
    });
    ADAPTER[<name>].process(<node>);
Суть адаптера - создавать представление для пользователя. Например дом-элемент на котором использовали адаптер `fileSize` показывает короткую запись (1gb, 5.4mb), но его .val аттрибут возвращает число-значение в байтах. Адаптеры для инпутов должны работать в обе стороны (установка отображения по .val и наоборот). Если при обьявлении адаптера указать селектор - элемент попадающий под такой селектор будет обрабатываться автоматически пр прогонке `ENGINE.processDom(<node>)`.


## conf
Конф фактически не является выделенной моделью, однако правила его обьявления точно такие-же. Базовый конф выглядит так:

    CONF = {
        engine: {},
        project: {}
    }
Далее его дополняют данные из соответствующих папок (как с моделями). Дописывать конф из других мест крайне нежелательно.


## editor
Редактор - набор правил для управления базовым crud обьекта соответствующей серверной модели. Обьявление редактора выглядит так:

    new eEditor(<name>, <type>, {
        lvl: null,
        form: function(obj) { return {}; },
        hiddenForm: [],
        langPrefix: null,
        onsubmit:   function(data, obj) { log(data, obj); },
        button:     function(obj) {
            var node = cr('div', 'asBtn fa');
            node.attach(cr('span').VAL('editor'));
            return node;
        }
    });
Детальнее расписывать не буду т.к. editor устарел, не его смену пришел editor2, однако стоит заметить, что даже в старом коде найти прямое создание editor весьма проблемно, т.к. в основном они обьявлены через функцию

    ENGINE.prepEditor(<model>,<{data}>,<{customData}>);
Суть которой в автоматическом создании editor с <type> create и update.


## editor2
Актуальный вариант редактора. https://github.com/Jollix/JS-Engine-Documentation/wiki/JS-models---editor2


## editorField
https://github.com/Jollix/JS-Engine-Documentation/wiki/JS-models---editorField


## event
https://github.com/Jollix/JS-Engine-Documentation/wiki/JS-models---Event


## layer
https://github.com/Jollix/JS-Engine-Documentation/wiki/JS-models---Layer


## log
Логгер, вызывается вручную, хранит данные в localstorage, но с ограничением на кол-во записей. Конструктор:

    new eLog(<name>, <items-limit>);
    
Пишем в лог:

    LOG[<name>].write(<key>, <data>[, <{params}>]);
    
* key - строка - ключ
* data - данные(произвольные)
* params - словарь параметров, на данный момент использование одно - `{format:'obj'}` заставит при печати лога выводить `data` адекватно, если туда попал обьект

Читаем лог:

    LOG[<name>].read(<lines>);
    
Выводим `<lines>` последних записей

Выставляем авточтение(tail):

    LOG[<name>].setTail(<true/false>);


## parse
Парсер данных (аля parseInt, parseFloat) для произвольных типов.

Пример:

    new eParse('form', {
        parse: function(obj) {
            var form = new FormData();
            
            mapO(obj, function(val, key) {
                if ( typeof(val) == 'object' && val.constructor == Array ) {
                    form.append(key, val[0], val[1]);
                } else {
                    form.append(key, val);
                }
            });
            
            return form;
        }
    });

    window.parseForm = PARSE.form;


## pop
Поп-ап TBD!


## processor
Процессор dom-элементов TBD!


## protocol
Протокол общения с чем-либо TBD!


## scenario
Сценарий, позволяет выполнять callback-функции автоматически, на основании отрабатывания других callback-функций. TBD!


## storage
Хранилище данных. Занимается хранением и нормализацией данных. TBD!


## subprogram
Подпрограмма - отдельный обработчик чего-либо TBD!


## svg
Конструктор svg. Позволяет нативно вставлять svg inplace в html или с base64 кодировкой на бекграунд dom-элемента.
Умеет переписывать аргументы (fill например)

Конструктор:

    new eSvg(<name>, <content>, <{data}>);
    
* name - идентификатор
* content - строка - код svg, не включая тег svg (только внутренности), обертка svg подставляется по факту генерации.
* data - словарь параметров, содержит 2 пункта - `size` и `params`, где первый - размер в формате 'WIDTHxHEIGHT'('100x100'), второй - словарь аттрибутов для генерации svg.

Пример обьявления:

    new eSvg('mesh', '<path d="M1,2l1,-1l-1,-1l-1,1z"></path>' , { size: '2x2'});
    new eSvg('closeModal', '<g><polyline fill-rule="evenodd" clip-rule="evenodd" fill="none" stroke="#1469EB" stroke-width="2" stroke-miterlimit="10" points="1.1,1.3 11,11.3 1.1,21.3 	"></polyline><polyline fill-rule="evenodd" clip-rule="evenodd" fill="none" stroke="#1469EB" stroke-width="2" stroke-miterlimit="10" points="21.1,21.3 11.2,11.3 21.1,1.3 	"></polyline></g>', {
        size: '22.2x22.4',
        params: {
            'enable-background':'new 0 0 22.2 22.4',
            'xml:space':'preserve'
        }
    });

Пример использования:
    
    var nodes = S('div');
    SVG.mesh(nodes[0]);//- Добавляем как xml
    SVG.mesh.bg(nodes[1]);//- Выставляем через стиль
    SVG.mesh(nodes[2],{fill:'#f00'});//- xml, дописываем аттрибут fill
    
Важно: последний пример менее эффективный, т.к. в отличии от первых двух будет собран сзаново из строк, а не взят из кеша.

## table
Старый вариант таблиц - не рассписываю - пора переходить на `table2`


## table2
Актуальные таблицы TBD!


## validator
Валидатор dom-элементов на основании предоставленной функции или регулярного выражения.
Конструктор:

    new eValidator(<name>, <checker>[, <is_custom>]);
    
* name - идентификатор валидатора
* checker - функция принимающая значение, возвращающая true/false - результат валидации. Также можно просто передать просто регулярное выражение
* is_custom - boolean, default: false, если поставить true вместо значения в <checker> прилетят self-ссылка на валидатор и все аргументы переданные при вызове.
Подсветкой в таком случае также прийдется управлять вручную.

Пример:

    new eValidator('email', /^[-0-9a-z+_]+(?:\.[-0-9a-z+_]+)*@(?:[a-z0-9\-]+\.)+[-a-z0-9]{2,}$/i);
    new eValidator('pwdMatch',function(self, t1, t2){
        function check() {
            return t1.val.rp(' ', '') != '' && t1.val == t2.val;
        }
        function match() {
            self.runSingle(t1, check);
            return self.runSingle(t2, check);
        }
        t1.onkeyup = match;
        t2.onkeyup = match;
        return match();
    }, true);

Пример использования:

    if ( VALIDATOR.email(S('input')[0]) ) { alert('Ok'); }
    
Стоит отметить, что после первого вызова валидатора он прицепится на onkeyup инпута - таким образом подсветка остается интерактивной.


## view
Конструктор отображения отдельно взятого обьекта. Также включает HTML-инжектор. Может быть прилинкован к `ORM` с целью автообновления. TBD!

