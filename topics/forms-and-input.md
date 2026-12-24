# Forms, Input & Focus interview questions

TextField, TextEditingController, Form validation, FocusNode, input formatters, keyboard insets. Junior · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/forms-and-input/)** · [All Flutter topics](../README.md#all-topics)

### 1. What is a `TextEditingController`, and why must it be created in `State` rather than in `build`?

A `TextEditingController` holds a field's current value (the text, the selection and the IME composing range) and lets you read, set and listen to it. Created in `build`, it is replaced by a new empty one on every rebuild, so the typed text vanishes.

[Full answer →](https://irbisa.com/topic/forms-and-input/what-is-a-texteditingcontroller/)

### 2. What is the difference between `TextField` and `TextFormField`?

`TextFormField` is a `TextField` wrapped in a `FormField<String>`: it registers with the enclosing `Form` and adds `validator`, `onSaved`, `initialValue` and `autovalidateMode`, showing the validator's message as the field's error.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65517)

### 3. How do you validate a form in Flutter: what do `Form`, `GlobalKey<FormState>` and `validator` each do?

`Form` groups `TextFormField`s, a `GlobalKey<FormState>` gives you access to its state, and each field's `validator` returns an error message or `null`. On submit you call `_formKey.currentState!.validate()`: it runs every validator, shows the messages and returns `true` only if all passed.

[Full answer →](https://irbisa.com/topic/forms-and-input/how-do-you-validate-a-form-in-flutter/)

### 4. What is the difference between `onChanged`, `onSubmitted` and a `TextEditingController` listener?

`onChanged` fires when the user edits the text, `onSubmitted` when they press the keyboard's action key, and a controller listener fires on every change of the value, including a caret move and text you set in code.

[Full answer →](https://irbisa.com/topic/forms-and-input/what-is-the-difference-between-onchanged-onsubmitted/)

### 5. What do `labelText`, `hintText`, `helperText` and `errorText` do in an `InputDecoration`, and why does the form jump when an error appears?

All four are drawn by `InputDecorator` inside the field's own box. The label floats, the hint shows while the field is empty and focused (or has no label), and helper and error share the line under the field; if there was no helper line, `errorText` adds one, the field grows and everything below moves.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65503)

### 6. What do `keyboardType`, `textInputAction` and `textCapitalization` control on a `TextField`?

They configure the on-screen keyboard, not the value: `keyboardType` picks the layout, `textInputAction` sets the action key, `textCapitalization` sets the shift state. None of them stops the user from entering anything else.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65504)

### 7. What does `Scaffold.resizeToAvoidBottomInset` do, and why can the keyboard still cover your form's button?

With `resizeToAvoidBottomInset: true` (the default) the `Scaffold` shrinks its body by the keyboard's height. It cannot make a fixed `Column` scroll, so whatever no longer fits overflows or ends up hidden; the body itself has to be scrollable.

[Full answer →](https://irbisa.com/topic/forms-and-input/what-does-scaffold-resizetoavoidbottominset-do/)

### 8. After `validate()` passes you call `save()`, and the model is still empty. Where does a `Form` actually keep its values?

The `Form` stores no values. Each field keeps its own value in its `FormFieldState`, and `save()` only calls every field's `onSaved`; if you wrote no `onSaved`, nothing is written anywhere.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65505)

### 9. Find the bug: the edit-profile form shows an empty Name field even after the profile has loaded.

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

`initialValue` is read only once, when the field's `FormFieldState` is created. On the first build `_profile` is still null, so the field starts empty, and the rebuild after loading hands the name to a field that ignores it.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65521)

### 10. A sign-up form opens already covered in red errors. Which `autovalidateMode` causes that, and which would you use instead?

That is `AutovalidateMode.always`: it runs every validator on every build, the first one included, so an untouched form is already full of errors. Use `onUserInteraction` or `onUnfocus` instead, plus an explicit `validate()` on submit.

[Full answer →](https://irbisa.com/topic/forms-and-input/a-sign-up-form-opens-already-covered-in-red-errors/)

### 11. You show the server's "email already registered" error like this, and it stays after the user fixes the email. Why, and what is the fix?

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

`decoration.errorText` is your own state, not the form's: `TextFormField` only overlays the validator's message when there is one, and nothing resets `_serverError` when the user types. So the old server message stays until you clear it yourself.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65519)

### 12. What is a `FocusNode`, and how do you move focus to the next field and dismiss the keyboard?

A `FocusNode` is a field's place in the focus tree, which lives next to the widget tree; the node with primary focus receives keyboard input. You move focus with `requestFocus()` or `nextFocus()` and close the keyboard by unfocusing.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65507)

### 13. The keyboard shows a Next key, but pressing it leaves the cursor in the email field. What is wrong with this code?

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

Providing `onEditingComplete` replaces the default action-key handling, and that default is what calls `nextFocus()` for `TextInputAction.next`. With your callback in place, Next only saves the draft and focus stays where it was.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65520)

### 14. How do you build an input mask with a `TextInputFormatter`, and why does the caret jump to the end after every keystroke?

A formatter's `formatEditUpdate(oldValue, newValue)` returns a whole `TextEditingValue`, so it decides where the caret goes too. Setting it to `text.length` pins it to the end; instead count the digits left of the caret and place it after the same number of digits in the masked text.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65509)

### 15. A `validator` must be synchronous, so how do you show a server-side check like "username is taken" while the user types?

Keep the network call out of the validator. Debounce `onChanged`, store the server's answer in the `State`, and let the synchronous validator return the message that is already there.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65508)

### 16. Your date picker sits inside a `Form`, but `validate()` ignores it and `save()` never sees its value. How do you make a non-text widget a real form field?

Subclass `FormField<T>`. It owns the value and the error text and (the part a hand-made widget never does) registers itself with the enclosing `Form`, so `validate()`, `save()` and `reset()` reach it.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65512)

### 17. The OS password manager never offers to fill or save your login form, and the SMS code is typed by hand. What does autofill need in Flutter?

Autofill is a contract with the OS: fields need `autofillHints`, they must sit inside one `AutofillGroup`, and you should finish the autofill context after a successful sign-in.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65511)

### 18. With a Bloc driving a search field, characters get lost when typing fast and the caret jumps to the end. Who should own the text?

The `TextEditingController` should own the text and the caret. If you assign `controller.text` from every emitted state, you reset the caret and race the keyboard, so characters get lost.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65513)

### 19. Text typed into a form disappears after rotating the phone. What was destroyed, and when do you actually need `RestorableTextEditingController`?

Rotation is not the culprit: in Flutter it is just a resize, and every `State` survives it. Text that vanishes on rotation means the field's `Element` was unmounted and rebuilt; restoration is only for process death.

[Full answer →](https://irbisa.com/topic/forms-and-input/text-typed-into-a-form-disappears-after-rotating-the-phone/)

### 20. A 30-field form built with `ListView.builder` loses typed values and error messages once a field scrolls off screen. What causes it and what do you change?

`ListView.builder` unmounts children that scroll out of its cache area, and everything they owned dies with them: the row's `TextEditingController` and its `FormFieldState`. The text is not hidden, it is gone.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65515)

### 21. This upper-casing formatter scrambles words typed with predictive keyboards and Japanese IMEs. What is `TextEditingValue.composing`, and what is wrong here?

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

While an IME is composing a word, the field holds provisional text marked by `composing`, a range the platform owns. This formatter rewrites the text under that range but returns the incoming `selection` and `composing` unchanged, so Flutter and the keyboard stop agreeing on what is on screen.

[Full answer →](https://irbisa.com/topic/forms-and-input/#q-65516)
