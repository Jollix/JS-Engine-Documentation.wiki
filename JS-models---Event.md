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
