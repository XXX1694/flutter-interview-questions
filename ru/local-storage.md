# Локальное хранилище: вопросы на собеседовании

SharedPreferences, sqflite, Hive, flutter_secure_storage. Middle · 25 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/local-storage/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. Когда использовать `SharedPreferences`, sqflite, Hive и `flutter_secure_storage`?

Выбирайте по форме данных: key-value для настроек, настоящая база для записей, платформенное хранилище для секретов.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/when-would-you-use-sharedpreferences-sqflite-hive-or-flutter-secure-storage/)

### 2. Как открыть базу sqflite и выполнить базовый CRUD?

Откройте файл один раз через `openDatabase` (путь берётся из `getDatabasesPath()`), создайте таблицы в `onCreate`, а дальше пользуйтесь `insert`, `query`, `update` и `delete`; значения передаются в map или как плейсхолдеры `?` в `where`, но никогда не через интерполяцию строк.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/how-do-you-open-a-sqflite-database-and-do-basic-crud-on-it/)

### 3. Какие типичные ловушки SharedPreferences и как их избегать?

`SharedPreferences` представляет собой маленький, нетипизированный, нереактивный и незашифрованный key-value файл: загрузите его до того, как он понадобится UI, храните в нём только небольшие настройки и никогда не храните секреты.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-1201)

### 4. Что такое `path_provider` и в какую директорию класть файл: documents, application support, temporary или cache?

`path_provider` возвращает платформенные директории вашего приложения; выбирайте, ответив на вопрос: это контент пользователя, данные приложения или то, что можно получить заново.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-1205)

### 5. Вставка в sqflite падает, как только вы передаёте `DateTime`: как правильно хранить и читать даты, bool и enum?

sqflite умеет биндить только `num`, `String`, `Uint8List` и `null`, потому что SQLite хранит лишь числа, текст и байты; всё остальное преобразуйте в `toMap`/`fromMap` модели (или через `TypeConverter` из drift), но не в местах вызова.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61305)

### 6. Чем отличаются legacy `SharedPreferences`, `SharedPreferencesAsync` и `SharedPreferencesWithCache`?

Они различаются тем, где находится источник истины: legacy `SharedPreferences` кеширует все ключи в Dart, `SharedPreferencesAsync` ходит на платформу при каждом вызове, а `SharedPreferencesWithCache` кеширует только разрешённые вами ключи.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61313)

### 7. Нужно посмотреть, что приложение реально записало на диск тестового устройства: где лежат эти файлы и чем их открыть?

Любое хранилище представляет собой просто файл в песочнице приложения, поэтому вытащите файл на свою машину и откройте обычным десктопным инструментом.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61304)

### 8. Как обрабатывать миграции схемы в sqflite?

Увеличьте `version` в `openDatabase` и доводите старые базы до актуальной схемы в `onUpgrade` шагами `if (from < N)`; `onCreate` должен сразу создавать последнюю схему.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-1202)

### 9. Релиз 2 добавляет колонку `due_at`. У обновившихся всё в порядке, а чистые установки падают с `no such column: due_at`. Почему?

```dart
Future<Database> openDb(String path) => openDatabase(
  path,
  version: 2,
  onCreate: (db, version) async {
    await db.execute(
        'CREATE TABLE tasks(id INTEGER PRIMARY KEY, title TEXT NOT NULL)');
  },
  onUpgrade: (db, oldVersion, newVersion) async {
    if (oldVersion < 2) {
      await db.execute('ALTER TABLE tasks ADD COLUMN due_at INTEGER');
    }
  },
);
```

На чистой установке sqflite вызывает только `onCreate`, а не `onUpgrade`, и сразу помечает файл версией 2. Этот `onCreate` по-прежнему создаёт таблицу версии 1, поэтому колонка `due_at` так и не появляется.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61315)

### 10. Как работают type adapters и шифрование box-ов в Hive?

Hive хранит объекты в «боксах», то есть в файлах с ключами-строками или числами. Чтобы сохранить свой класс, ему нужен `TypeAdapter`, который умеет читать и писать каждое поле: его пишут руками или генерируют из аннотаций.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-1203)

### 11. Как `flutter_secure_storage` на самом деле защищает данные на iOS и на Android?

Это тонкая обёртка над платформенным защищённым хранилищем, поэтому реальные гарантии даёт платформа: Keychain на iOS и ключ в Keystore на Android.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/how-does-flutter-secure-storage-actually-protect-data-on-ios-and-on-android/)

### 12. Когда выбрать Drift вместо raw sqflite?

Берите Drift, когда нужны проверяемые при компиляции запросы, стримы, которые переизлучают данные при изменении таблиц, и тестируемые миграции; для горстки запросов хватит чистого sqflite.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/when-would-you-choose-drift-over-raw-sqflite/)

### 13. Что такое Isar и ObjectBox и когда они побеждают sqflite?

Isar и ObjectBox представляют собой NoSQL объектные базы на нативном коде с Dart-биндингами: вы кладёте в них Dart-объекты напрямую, без раскладывания по таблицам и строкам.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/what-are-isar-and-objectbox/)

### 14. Эта транзакция sqflite никогда не завершается, а в логе предупреждение, что база заблокирована: что не так?

```dart
Future<void> moveTask(Database db, int taskId, int listId) async {
  await db.transaction((txn) async {
    await txn.update('tasks', {'list_id': listId},
        where: 'id = ?', whereArgs: [taskId]);
    final count = Sqflite.firstIntValue(await db.rawQuery(
        'SELECT COUNT(*) FROM tasks WHERE list_id = ?', [listId]));
    await txn.update('lists', {'task_count': count},
        where: 'id = ?', whereArgs: [listId]);
  });
}
```

Внутри транзакции вызывается `db.rawQuery` вместо `txn.rawQuery`. sqflite ставит любой вызов на `db` в очередь до конца открытой транзакции, а транзакция ждёт этот вызов, то есть ждёт сама себя вечно.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61314)

### 15. Найдите баг: этот `NotesDao` проходит юнит-тесты, но на экране, который одновременно грузит и сохраняет данные, часть вызовов падает с `DatabaseException`.

```dart
class NotesDao {
  NotesDao(this.path);
  final String path;

  Future<T> _use<T>(Future<T> Function(Database db) body) async {
    final db = await openDatabase(path);
    try {
      return await body(db);
    } finally {
      await db.close();
    }
  }

  Future<List<Map<String, Object?>>> all() => _use((db) => db.query('notes'));
  Future<int> add(String text) => _use((db) => db.insert('notes', {'text': text}));
}
```

`openDatabase` возвращает один общий `Database` на путь, поэтому `close()` в `finally` одного вызова закрывает его под всеми остальными вызовами, которые уже выполняются и ещё не дошли до базы; они падают с `DatabaseException` о закрытой базе (вызовы, начатые позже, просто откроют её заново).

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61316)

### 16. Импорт JSON-выгрузки на 20 МБ подвешивает интерфейс на четыре секунды, хотя каждый вызов хранилища идёт через await: куда на самом деле уходит время?

`await` лишь уступает управление между кусками работы, но не уносит их из изолята: зависание даёт синхронный Dart-код (`jsonDecode` на 20 МБ и цикл сборки моделей).

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/importing-a-20-mb-json-export-freezes-the-ui-for-four-seconds-even-though-every/)

### 17. Пользователи жалуются, что приложение съедает гигабайты места на диске. Как понять, куда оно ушло, и удержать его в рамках?

За разрастанием хранилища почти всегда стоит кэш, которому не задали правило вытеснения. Сначала измерьте каждую директорию, потом задайте бюджет каждой корзине.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61301)

### 18. Список, построенный из sqflite, не обновляется, когда фоновая синхронизация пишет новые строки: как сделать локальное хранилище реактивным без поллинга?

sqflite не сообщает об изменениях вообще никак, поэтому либо все записи идут через один объект, который заодно публикует событие, либо берите хранилище, которое само следит за таблицами.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61308)

### 19. Что нужно стереть при выходе пользователя из аккаунта и о чём обычно забывают?

Выход из аккаунта означает уничтожение всех копий данных пользователя на устройстве, а не переход на экран входа.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61303)

### 20. Что идёт не так при конкурентной записи в локальную БД и как этого избежать?

Локальная база кажется однопользовательской, но в неё одновременно пишут UI, фоновая синхронизация и обработчик уведомлений, часто из разных изолятов.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-1208)

### 21. Запрос в sqflite был мгновенным на 500 строках и занимает две секунды на 50 000. Как диагностировать и починить?

Сначала выполните `EXPLAIN QUERY PLAN` для этого запроса. На таком объёме ответ почти всегда один: SQLite сканирует таблицу там, где должен искать по индексу.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61302)

### 22. Пользователи, поднявшие новый телефон из бэкапа, жалуются, что приложение открывается пустым или падает на базе: что сделал восстановленный бэкап?

Восстановление возвращает ваши файлы, но не ключи, привязанные к устройству (ключи Android Keystore его никогда не покидают), поэтому на новом телефоне оказывается зашифрованная база, ключа от которой больше нет.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61306)

### 23. Пакет key-value хранилища, на котором построено приложение, заброшен: как перевезти локальные данные уже выпущенного приложения в новое хранилище и ничего не потерять?

Считайте это односторонней миграцией данных, которая выполняется не больше одного раза на установку, переживает убийство процесса и проверяется до удаления старой копии.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61309)

### 24. Фоновый обработчик FCM увеличивает счётчик в SharedPreferences и Hive, но интерфейс видит новое значение только после перезапуска: почему?

Фоновый обработчик работает в собственном изоляте со своей Dart-памятью, поэтому любое хранилище, кеширующее состояние в Dart, получает две копии, которые протухают и затирают друг друга.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61310)

### 25. В Crashlytics ровным ручейком идут ошибки «database disk image is malformed»: как найти причину и вернуть этих пользователей в рабочее состояние?

SQLite почти никогда не портит себя сам, поэтому каждое такое сообщение читайте как «файл трогали снаружи», и проектируйте так, чтобы потеря локальной базы была неудобством, а не потерей данных.

[Полный ответ →](https://irbisa.com/ru/topic/local-storage/#q-61311)
