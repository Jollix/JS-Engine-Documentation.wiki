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