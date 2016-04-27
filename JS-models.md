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
Актуальный вариант редактора. Работает с произвольными методами, в отличии от editor создается сам по себе, без функции-обертки. Поддерживает наследование, сам следит за порядком, автоматически отслеживает зависимости (и запрашивает недостающие данные), умеет readonly режим. Важно отметить, что теперь за конкретные типы полей отвечает отдельная модель `editorField`. Конструктор:

    new eEditor2(<model>, <type[s]>, {
        inherit: <listString>,
        level: <int>,
        langPrefix: <string>,
        schema: <schema>,
        lschema: <schema>,
        group: <groups>,
        order: <listString>,
        objschema: function(obj, data) {},
        onshow: function(<node>, <obj>, <self>) {},
        defaultObject: <dict>,
        readonly: <bool>,
        cls: <string>,
        form_lang_selector: function(<self>, <lang-string>) {},
        prep: <list>,
        data_proxy: function(<obj>, <basedata>, <langdata>) {},
        cast_method: <dict>
    }, <is_direct>);
* <model> - название модели, в основном указывается серверная модель, однако можно использовать любой идентификатор. Например в базовай поставки есть editor2 для модели `_page` - такой сервеной модели нет, но этот редактор используется в качестве основы для всех моделей нуждающихся в SEO-полях и остальной специфичной для страниц информации.
* <type[s]> - тип, или перечень типов для этого editor2. Чаще всего здесь можно встретить crud-методы, иногда можно встретить `view` - специальный метод для просмотра без редактирования, подробнее об этом ниже.

## editorField
## event
## layer
## log
## parse
## pop
## processor
## protocol
## scenario
## storage
## subprogram
## svg
## table
## table2
## validator
## view