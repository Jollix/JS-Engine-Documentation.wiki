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
