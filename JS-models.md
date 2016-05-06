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
Описывает отображение и поведение полей для editor2.
Конструктор:

    new eEditorField(<name>, <{data}>);
    
Дефотный `<{data}>` выглядит так:

    {
        required: false,
        unique: false,
        nokey: false,
        validator: null,
        require_validator: f(val) { return def(val) && val.rp(/\s+/g,'').length > 0; },
        placeholder: '',
        build: f(self, data) {
            var newNode = cr('input').attr({type:'text'});
            return newNode;
        },
        buildView: f(self, data) {
            var newNode = cr('div');
            return newNode;
        },
        wrap: f(self, data, is_readonly) {
            var fullSet = cr('div','line');
            var label = fullSet.cr('div','key');
            var info = fullSet.cr('div','info');
            var input;
            if ( is_readonly ) {
                input = self.data.buildView(self, data);
            } else {
                input = self.data.build(self, data);
            }
            
            input.selfInfo = info;
            fullSet.attach(input);
            fullSet.cr('hr','wClear');
            return {
                fullSet : fullSet,
                label   : label,
                info    : info,
                input   : input
            };
        },
        onset: f(node, data, func) { tm(func); },
        postprocess: f(self, data, nodes) {},
        autofill: f(node, data, obj, upd, lupd) {}
    }

Любой ключ можно переписать. Также может быть дописано произвольное кол-во своих ключей - все они будут доступны в конструкторе dom-репрезентаций.
В момент коструирования editor2 передает свой набор параметров, которым спопсобен переписать любые из данных полей.

* `required` - boolean запрещает submit редактора до выполнения `require_validator`
* `unique` - boolean проверяет наличие обьектов с таким значением перед отправкой, блокирует submit
* `nokey` - boolean скрывает лейбу
* `validator` - function блокирует submit редактора до выполнения (если поле заполняли)
* `require_validator` - function блокирует submit до выполнения, если `required` true
* `placeholder` - string задумывался как placeholder для инпутов. Не реализовано.
* `build` - function конструктор инпута
* `buildView` - function конструктор readonly
* `wrap` - function обертка описывающая процедуру генерации общего блока, лейбу, информационный блок и инпут. Все 4 mondatory.
* `onset` - function выполняется перед тем, как editor2 начнет проставлять значения своего обьекта в поля. Если переданая в onset финкция(3й аргумент) не будет выполнена - editor2 приостановит свое выполнение.
* `postprocess` - function выполняется в самом конце процесса получения dom-репрезентации. В data прилетает изначальный словарь параметров(не переписаный editor2), в nodes словарь из 4х дом-элементов(результат выполнения wrap).
* `autofill` - function используется в процессе валидации поля, в случае если значение не указано, или равно пустой строке. Параметры - node - инпут, data - текущий набор параметров, obj - обьект, с которым работает editor2, upd - словарь не языковых данных, updl - словарь ключ-язык(ru,en), значение - словарь языковых данных

## event
Глобальный менеджер событий, имеет несколько применений:

`EVENT.data` - Словарь данных, которые обычно можно забрать только из соответствующего события, или относящихся к таковым, например позиция курсора, состояние нажатия Shift, Ctrl, Alt

`EVENT.on(<key>,<data>[,<is_global>])`, `EVENT.emit(<key>,<data>)` - Первое создаст обработчик события (SLOT), второе - запустит соответствующих слушателей (SIGNAL).
Такие события итеративные, т.е. EVENT.emit('a.b.c') запустит сперва все обработчики EVENT.on('a.b.c') в порядке создания, затем все EVENT.on('a.b'), затем все EVENT.on('a').
Опциональный флаг is_global устанавливает глобальное(не очищающееся при переходе) событие, default: false

`EVENT[<eventname>]` - Собственно очередь выполнения при исполнении события.

Пример конструктора:

    new eEvent(<name>, <{data}>, <oninit>);
    
Словарь параметров `<{data}>` по-умолчанию:

    {
        initiator: document,
        ontrigger: function(ev){},
        onfinish:  function(){},
        executeactors: []
    }

* initiator - обьект-инициатор события
* ontrigger - функция-обработчик, получает 1 аргумент-событие
* onfinish - задумывалась как функция-финализатор, не реализовано
* executeactors - список <name> событий, которые должны быть инициированы автоматически после отрабатывания ontrigger

Пример обьявления:

    new eEvent('mousemove', {
        ontrigger: function(ev) {
            EVENT.data.cursor = {
                x:ev.clientX,
                y:ev.clientY,
                sx:ev.screenX,
                sy:ev.screenY
            };
        }
    });

Пример использования:

    EVENT.mousemove.push(function() { console.log('local event triggered'); });
    EVENT.global.mousemove.push(function() { console.log('global event triggered'); });

Глобальные события не очищаются при переходе

## layer
Слой - выделеный dom-элемент, может содержать произвольный контент и адрес(href).
Работа с html-контентом производится в рамках слоя, т.е. переходя по ссылке мы не клиента отправляем по ней, а конкретный слой.
Работа со слоями и ссылками автоматизирована(не нужно слой выбирать руками) за счет менеджера слоев(см.ниже).

Переход по ссылке происходит так: `Очистка` -> `AJAX-запрос` -> `Подстановка ссылки` -> `Подстановка данных` -> `Обработка элементов`

В базовой поставке существует 2 слоя - main и pop.

Конструктор:

    new elayer(<name>, <{data}>);
    
Дата имеет дефолт:

    {
        dom             : cr('div'),
        select          : ['.dynamicBlock'],
        parent          : null,
        parentUrl       : function() { return '/'; },
        hide            : function() {},
        getData         : function(self, url, func, params) {/* hidden */},
        parseDom        : function(self, domFilter, url, func, params) {/* hidden */},
        fetchLang       : function(self, dom) {/* hidden */},
        fetchSelection  : function(self, domFilter) {/* hidden */},
        fetchHistory    : function(self, url) {/* hidden */},
        ontravel        : function(){}
    }

Часть функций в данном примере скрыта `/* hidden */` - это корневые обработчики, они вынесены в `<{data}>` из-за потенциальной необходимости их заменять, однако делать это стоит исключительно в крайней необходимости и с очень четким пониманием происходящего.

* dom - ссылка на dom-элемент - обертку (у main это document)
* select - список селекторов для подстановки данных после ajax-запроса
* parent - строка - name-reference на родительский слой ( для pop это 'main' )
* parentUrl - функция - правило как получить из текущей ссылки ссылку для родителя. Испоьзуется в случае, когда слой перешел по адресу, у него есть родитель, родитель не адресован.
* hide - функция, описывает что нужно сделать при закрытии слоя (слой POP, нарпимер, прячет свое отображение)
* ontravel - функция, выполняется сразу после успешного перехода по адресу. Получает self(экземпляр слоя) и словарь params.

### layer -> ontravel params
Словарь из трех boolean-значений:

* noHistory - данный переход не трогает ссылку
* noHide - после данного перехода не выполняется hide
* is_fetchPos - является-ли данный переход фетчем страницы (обычно при таком раскладе не обрабатывают dom)

### layerManager (LM)
Менеджер слоев `window.LM` - интерфейс для автоматизированой работы со слоями.
Чаще всего используется:

    LM.go(<href>)
    
Получив подобную комманду менеджер слоев определит, в каком слое нужно отобразить контент, затем выдаст комманду этому слою на переход.
В файле `libs/js/project/engineConf.js` определен `CONF.engine.layer` - это и есть конфиг путей, по которому `LM` определяет, какой слой отправить по ссылке.

Пример:

    CONF.engine.layer = {
        pop: [
            "///page/".split('/'),
            "///exchange/".split('/'),
            "///transaction/".split('/'),
            "///newsitem/".split('/'),
            "///faq/".split('/'),
            "///instruction/".split('/'),
            "///ticket/".split('/')
        ],
        paper: [
            "///settings/".split('/')
        ]
    }
    
Пример слоя main:

    new eLayer('main', {
        dom: document,
        select: CONF.engine.dynamicPageSelectors,
        ontravel: function(l, params) {
            
            ENGINE.apiPageWork();
            
            if ( params && !params.is_fetchPos ) {
                ENGINE.clear();
                SCENARIO.page.run();
            }
            
            EVENT.emit('goPage');
        }
    });
    
Пример слоя pop:

    new eLayer('pop', {
        select: CONF.engine.dynamicPopSelectors,
        parent: 'main',
        fetchLang: function(){},
        ontravel: function(self, params) {
            if ( self.dom._currentPop != POP.window ) {
                POP.window.show(self.dom);
            }
            if ( params && !params.is_fetchPos ) {
                ENGINE.processDom(self.dom);
            }
        },
        hide: function() {
            POP.window.hide({noOnHide:true});
        }
    });

    LAYER.pop.dom._onpopclose = function() {
        LAYER.main.go();
    }

    LAYER.pop.dom.cr('div','content');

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