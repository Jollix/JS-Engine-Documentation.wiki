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
