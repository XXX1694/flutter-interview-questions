# Формы, ввод и фокус: вопросы на собеседовании

TextField, TextEditingController, валидация Form, FocusNode, форматтеры ввода, клавиатура. Junior · 21 вопрос.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/forms-and-input/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Что такое `TextEditingController` и почему его нужно создавать в `State`, а не в `build`?

`TextEditingController` хранит текущее значение поля (текст, выделение и диапазон, который ещё набирает IME) и позволяет читать, задавать и слушать его. Если создать его в `build`, каждый ребилд заменяет его новым пустым, и набранный текст исчезает.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/what-is-a-texteditingcontroller/)

### 2. Чем `TextField` отличается от `TextFormField`?

`TextFormField` представляет собой `TextField`, обёрнутый в `FormField<String>`: он регистрируется в ближайшем `Form` и добавляет `validator`, `onSaved`, `initialValue` и `autovalidateMode`, показывая сообщение валидатора как ошибку поля.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65517)

### 3. Как валидировать форму во Flutter: за что отвечают `Form`, `GlobalKey<FormState>` и `validator`?

Форма объединяет `TextFormField`-ы, `GlobalKey<FormState>` даёт доступ к её состоянию, а `validator` каждого поля возвращает текст ошибки или `null`. При отправке вы вызываете `_formKey.currentState!.validate()`: он запускает все валидаторы и возвращает `true`, только если все прошли.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/how-do-you-validate-a-form-in-flutter/)

### 4. Чем отличаются `onChanged`, `onSubmitted` и слушатель `TextEditingController`?

`onChanged` срабатывает, когда пользователь редактирует текст, `onSubmitted` срабатывает, когда он нажимает клавишу действия на клавиатуре, а слушатель контроллера срабатывает на любое изменение значения, включая перемещение каретки и текст, заданный из кода.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/what-is-the-difference-between-onchanged-onsubmitted/)

### 5. Что делают `labelText`, `hintText`, `helperText` и `errorText` в `InputDecoration` и почему форма «прыгает», когда появляется ошибка?

Все четыре рисует `InputDecorator` внутри блока самого поля. Label всплывает, hint виден, пока поле пустое и в фокусе (или без label), а helper и error делят строку под полем; если строки helper не было, `errorText` добавляет её, поле становится выше и всё ниже сдвигается.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65503)

### 6. За что отвечают параметры `keyboardType`, `textInputAction` и `textCapitalization` у поля `TextField`?

Они настраивают экранную клавиатуру, а не значение: `keyboardType` выбирает раскладку, `textInputAction` выбирает клавишу действия, `textCapitalization` задаёт состояние shift. Ни один из них не мешает ввести что-то другое.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65504)

### 7. Что делает `Scaffold.resizeToAvoidBottomInset` и почему клавиатура всё равно может закрыть кнопку формы?

При `resizeToAvoidBottomInset: true` (значение по умолчанию) `Scaffold` уменьшает body на высоту клавиатуры. Но заставить фиксированный `Column` скроллиться он не может, поэтому то, что больше не помещается, переполняется или оказывается скрытым; скроллиться должен сам body.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/what-does-scaffold-resizetoavoidbottominset-do/)

### 8. `validate()` прошёл, вы вызвали `save()`, а модель всё равно пустая. Где `Form` на самом деле хранит значения?

`Form` значений не хранит. Каждое поле держит своё значение в своём `FormFieldState`, а `save()` лишь вызывает `onSaved` у каждого поля; если `onSaved` вы не написали, никуда ничего не записывается.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65505)

### 9. Найдите баг: форма редактирования профиля показывает пустое поле Name даже после того, как профиль загрузился.

```dart
class _ProfileFormState extends State<ProfileForm> {
  Profile? _profile;

  @override
  void initState() {
    super.initState();
    widget.repo.load().then((p) { if (mounted) setState(() => _profile = p); });
  }

  @override
  Widget build(BuildContext context) => TextFormField(
        initialValue: _profile?.name,
        decoration: const InputDecoration(labelText: 'Name'),
      );
}
```

`initialValue` читается только один раз: когда создаётся `FormFieldState` поля. На первом билде `_profile` ещё null, поэтому поле стартует пустым, а ребилд после загрузки передаёт имя полю, которое его игнорирует.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65521)

### 10. Форма регистрации открывается уже вся в красных ошибках. Какой `autovalidateMode` это даёт и что использовать вместо него?

Это `AutovalidateMode.always`: он запускает все валидаторы на каждом build, включая первый, поэтому нетронутая форма уже полна ошибок. Используйте `onUserInteraction` или `onUnfocus`, а при отправке явно вызывайте `validate()`.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/a-sign-up-form-opens-already-covered-in-red-errors/)

### 11. Ошибку сервера «email уже зарегистрирован» показывают так, и она остаётся после того, как пользователь исправил email. Почему и как исправить?

```dart
String? _serverError; // set when the API rejects the email

TextFormField(
  controller: _email,
  autovalidateMode: AutovalidateMode.onUserInteraction,
  decoration: InputDecoration(
    labelText: 'Email',
    errorText: _serverError,
  ),
  validator: (v) => (v ?? '').contains('@') ? null : 'Enter a valid email',
)
```

`decoration.errorText` хранит ваше собственное состояние, а не состояние формы: `TextFormField` подставляет сообщение валидатора, только когда оно есть, а `_serverError` при наборе никто не сбрасывает. Поэтому старое сообщение сервера висит, пока вы не очистите его сами.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65519)

### 12. Что такое `FocusNode` и как перевести фокус на следующее поле и скрыть клавиатуру?

`FocusNode` задаёт место поля в дереве фокуса, которое существует рядом с деревом виджетов; ввод с клавиатуры получает узел с основным фокусом. Фокус переводят через `requestFocus()` или `nextFocus()`, а клавиатуру закрывают, снимая фокус.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65507)

### 13. На клавиатуре есть клавиша Next, но после нажатия курсор остаётся в поле email. Что не так с этим кодом?

```dart
Column(
  children: [
    TextField(
      controller: _email,
      textInputAction: TextInputAction.next,
      onEditingComplete: _saveDraft,
    ),
    TextField(controller: _password, obscureText: true),
  ],
)
```

Если передать `onEditingComplete`, он заменяет обработку клавиши действия по умолчанию, а именно она вызывает `nextFocus()` для `TextInputAction.next`. С вашим колбэком Next только сохраняет черновик, и фокус остаётся на месте.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65520)

### 14. Как сделать маску ввода через `TextInputFormatter` и почему каретка после каждого нажатия прыгает в конец?

`formatEditUpdate(oldValue, newValue)` форматтера возвращает целиком `TextEditingValue`, то есть решает и то, где стоит каретка. Если поставить её в `text.length`, она прибита к концу; вместо этого посчитайте цифры слева от каретки и поставьте её после того же числа цифр в маскированном тексте.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65509)

### 15. `validator` обязан быть синхронным. Как показывать серверную проверку вроде «имя занято», пока пользователь печатает?

Сетевой вызов не должен быть в валидаторе. Сделайте debounce для `onChanged`, сохраните ответ сервера в `State`, а синхронный валидатор пусть просто возвращает уже готовое сообщение.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65508)

### 16. Выбор даты стоит внутри `Form`, но `validate()` его игнорирует, а `save()` не видит значение. Как сделать нетекстовый виджет настоящим полем формы?

Унаследуйтесь от `FormField<T>`. Он хранит значение и текст ошибки и (чего самописный виджет никогда не делает) регистрируется в ближайшем `Form`, поэтому до него доходят `validate()`, `save()` и `reset()`.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65512)

### 17. Менеджер паролей ОС не предлагает ни заполнить, ни сохранить форму входа, а код из SMS вводят руками. Что нужно автозаполнению во Flutter?

Автозаполнение строится на контракте с ОС: полям нужны `autofillHints`, они должны лежать внутри одного `AutofillGroup`, а после успешного входа стоит завершить контекст автозаполнения.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65511)

### 18. Поле поиска управляется Bloc-ом, при быстром наборе теряются символы, а каретка прыгает в конец. Кто должен владеть текстом?

Текстом и кареткой должен владеть `TextEditingController`. Если присваивать `controller.text` из каждого нового состояния, вы сбрасываете каретку и конкурируете с клавиатурой за значение поля, поэтому символы теряются.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65513)

### 19. Текст, введённый в форму, пропадает после поворота телефона. Что было уничтожено и когда на самом деле нужен `RestorableTextEditingController`?

Поворот здесь ни при чём: во Flutter это просто изменение размера, и каждый `State` его переживает. Если текст пропадает при повороте, значит `Element` поля был размонтирован и построен заново; восстановление состояния нужно только при смерти процесса.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/text-typed-into-a-form-disappears-after-rotating-the-phone/)

### 20. Форма из 30 полей на `ListView.builder` теряет введённые значения и сообщения об ошибках, как только поле уезжает за экран. В чём причина и что менять?

`ListView.builder` размонтирует дочерние элементы, которые ушли за пределы области кэша, и всё, чем они владели, умирает вместе с ними: `TextEditingController` строки и её `FormFieldState`. Текст не скрыт, его больше нет.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65515)

### 21. Этот форматтер, переводящий текст в верхний регистр, портит слова при наборе с предиктивной клавиатурой и японским IME. Что такое `TextEditingValue.composing` и что здесь не так?

```dart
class ShoutFormatter extends TextInputFormatter {
  @override
  TextEditingValue formatEditUpdate(TextEditingValue old, TextEditingValue next) {
    return TextEditingValue(
      text: next.text.toUpperCase(),
      selection: next.selection,
      composing: next.composing,
    );
  }
}
```

Пока IME составляет слово, поле хранит предварительный текст, помеченный `composing`, то есть диапазоном, которым владеет платформа. Форматтер переписывает текст под ним, но возвращает входящие `selection` и `composing` как есть, поэтому Flutter и клавиатура расходятся во мнении о том, что на экране.

[Полный ответ →](https://irbisa.com/ru/topic/forms-and-input/#q-65516)
