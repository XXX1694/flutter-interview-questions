# Git и командная работа: вопросы на собеседовании

pubspec.lock и pubspec.yaml при merge, версия Flutter через FVM, ARB и сгенерированный Dart-код, хотфиксы релизов, reflog и bisect, pub workspaces. Junior · 18 вопросов.

**[Тренировать тему на irbisa.com →](https://irbisa.com/ru/topic/flutter-git-workflow/)** · [Все темы по Flutter](../README.ru.md#все-темы)

### 1. QA сообщает о крэше в сборке `2.3.0+41` из Google Play, вы делаете `git checkout v2.3.0` и коммитите исправление прямо там. Что такое коммит, ветка и `HEAD`, и куда попал фикс?

Коммит хранит снимок проекта со ссылкой на родителя, ветка служит подвижным именем для одного коммита, а `HEAD` показывает, что у вас сейчас извлечено. После `git checkout v2.3.0` в нём лежит голый хеш коммита, то есть **detached HEAD**, поэтому фикс не принадлежит ни одной ветке.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/qa-reports-a-crash-in-the-play-build-2-3-0-41-so-you-run-git-checkout-v2-3-0/)

### 2. Коллега смержил PR, который обновил `go_router` в `pubspec.lock`. Что делают с вашей рабочей копией `git fetch` и `git pull` и что нужно запустить после pull?

`git fetch` только скачивает новые коммиты и сдвигает `origin/main`, не трогая вашу ветку и файлы, а **`git pull`** после скачивания ещё и мержит или ребейзит эти коммиты в текущую ветку. После pull установите новый lock командой `flutter pub get`.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75802)

### 3. Ваша ветка `feature/onboarding` отстала от `main`, а `main` перешёл на новый Flutter в `.fvmrc`. Мержить `main` к себе или делать rebase, и когда rebase запрещён?

Оба способа приносят работу из `main`: merge добавляет один merge-коммит и не трогает ваши коммиты, а **rebase** переигрывает ваши коммиты поверх `main` как новые, с новыми хешами. Ребейзить можно только ветку, которую никто больше не стянул.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/your-feature-onboarding-branch-is-behind-main-which-has-moved-to-a-newer/)

### 4. Две ветки добавили строки в `lib/l10n/app_en.arb`, и merge дал в нём конфликт. Как его разрешить и что делать со сгенерированными классами локализации?

Оставьте в **ARB-файле** ключи обеих сторон, поправьте запятые в JSON и удалите маркеры, а Dart-классы пересоберите командой `flutter gen-l10n`, не сливая сгенерированный код вручную.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/two-branches-added-strings-to-lib-l10n-app-en-arb-and-the-merge-conflicts-there/)

### 5. Посреди правки виджета релизу 2.3 понадобился фикс крэша, который уже лежит в `main`. Как `git stash` и `git cherry-pick` помогут это сделать и что может пойти не так?

`git stash -u` откладывает незаконченные правки, чтобы можно было сменить ветку, **`git cherry-pick`** копирует коммит с фиксом из `main` в `release/2.3` как новый коммит, а `git stash pop` потом возвращает вашу работу.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75805)

### 6. Какие файлы Flutter-проекта не попадают в git и почему `android/local.properties` по-прежнему показывается изменённым после добавления в `.gitignore`?

**`.gitignore`** лишь не даёт добавить неотслеживаемые файлы, а файл, который Git уже отслеживает, так и остаётся в индексе; `git rm --cached android/local.properties` и коммит убирают его из репозитория, оставляя на диске.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75806)

### 7. Как добиться, чтобы все ноутбуки и CI собирали проект одним и тем же Flutter SDK, и какие файлы FVM кладутся в git?

Закрепите версию командой `fvm use 3.38.0`, которая пишет **`.fvmrc`**, и закоммитьте этот файл: разработчики запускают `fvm install`, CI читает тот же файл, а сам SDK в репозиторий не попадает.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75807)

### 8. После `git merge main` конфликтуют и `pubspec.yaml`, и `pubspec.lock`. Как их разрешить, не правя lock-файл руками?

`pubspec.yaml` слейте вручную, оставив зависимости обеих сторон, затем возьмите **`pubspec.lock`** из `main` и запустите `flutter pub get`: pub сохранит все версии, зафиксированные в `main`, и разрешит только то, что добавила ваша ветка.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75808)

### 9. Каждый раз начиная с запушенной истории ниже: где окажется повышение версии в `pubspec.yaml` после каждой команды и какая из них безопасна для `main`?

```shell
# main, already pushed; the working tree is clean
#   f7 Bump version to 2.4.0+57   <- HEAD (changed pubspec.yaml)
#   e6 Add promo banner
#   d5 Init

git reset --soft HEAD~1     # A
git reset --mixed HEAD~1    # B
git reset --hard HEAD~1     # C
git revert HEAD             # D
```

A, B и C сдвигают `main` обратно на `e6` и различаются только тем, куда девается правка версии: в индекс, в рабочую копию или в никуда. Только **`git revert`** (D) отменяет её новым коммитом и ничего не переписывает, поэтому для запушенной ветки подходит он.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75809)

### 10. В вашей ветке есть коммиты вроде «regenerate freezed», «fix analyzer» и «wip». Как навести порядок интерактивным rebase и почему пушить с `--force-with-lease`?

Запустите `git rebase -i origin/main` и превратите мусорные коммиты в строки `fixup` под их коммитами, чтобы правка модели шла вместе с пересобранным `*.freezed.dart`. Переписанной ветке нужен форс-пуш, и **`--force-with-lease`** откажет, если кто-то успел запушить.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75810)

### 11. Вы сделали `git reset --hard`, чтобы выбросить сломанный вывод `build_runner`, и вместе с ним пропали два коммита с работой над виджетами. Как их вернуть?

Reset только переставляет метку ветки, поэтому коммиты никуда не делись: **`git reflog`** перечисляет все положения `HEAD`, а `git reset --hard HEAD@{1}` или `git branch rescue <sha>` снова дают имя состоянию до reset.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75811)

### 12. Golden-тест для `ProductCard` начал падать где-то за последние 60 коммитов. Как найти сломавший его коммит через `git bisect run`?

Отметьте текущий коммит как плохой, а тег последнего хорошего релиза как хороший, и **`git bisect run`** будет извлекать середину диапазона, запускать golden-тест и делить диапазон пополам по коду выхода, пока не останется один коммит: для 60 коммитов это примерно шесть шагов.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75812)

### 13. Как должны выглядеть сообщения коммитов в репозитории Flutter-приложения и как Conventional Commits могут управлять строкой `version:` в `pubspec.yaml`?

Короткая тема в повелительном наклонении говорит, что изменилось, а тело объясняет зачем; с **Conventional Commits** (`feat:`, `fix:`, `feat!:`) инструмент вроде release-please вычисляет следующую версию и changelog прямо из истории.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75813)

### 14. Ваш pull request меняет 300 строк Dart и 2500 строк в `*.g.dart` и `*.freezed.dart`. Как сделать его удобным для ревью?

Пометьте сгенерированные файлы как **`linguist-generated`** в `.gitattributes`, чтобы GitHub их свернул, держите рукописную часть маленькой и напишите в описании, на что смотреть и как вы проверили изменения на обеих платформах.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75814)

### 15. Ветка с редизайном приложения живёт уже месяц и конфликтует с половиной `main`. Как её влить и как избежать этого в следующий раз?

Один раз смержите `main` в ветку, разрешите конфликты и проверьте на обеих платформах, затем вливайте работу частями; в следующий раз делайте редизайн прямо в `main` с первого дня за **фича-флагом**.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75815)

### 16. Вы запушили `config/prod.json`, который читает `--dart-define-from-file`, с секретным ключом Stripe внутри. Что делать и почему коммита с удалением файла недостаточно?

**Сначала смените ключ**: перевыпустите его в панели Stripe, потому что старое значение остаётся в каждом прежнем коммите, клоне и форке, а удаляющий коммит лишь прячет его из последней версии. Потом перепишите историю через `git filter-repo` и сделайте форс-пуш.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75816)

### 17. PR #73 добавил тёмную тему, и в `main` его откатили, когда сломался сплэш-экран. Исправленную ветку смержили снова, но тёмной темы в `main` всё равно нет. Почему?

```shell
git switch main
git merge --no-ff feature/dark-theme    # PR #73: ThemeData.dark and a settings toggle
git revert -m 1 HEAD                    # splash screen broke: undo the merge
git push

git switch feature/dark-theme
git commit -am "fix: read brightness after the splash route"
git switch main
git merge feature/dark-theme            # merges cleanly, one file changed
```

**Revert** убрал изменения тёмной темы, но не её коммиты: они по-прежнему входят в `main`, поэтому второй merge приносит только то, что появилось в ветке с тех пор, то есть однострочный фикс сплэша.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75817)

### 18. Три Flutter-приложения используют общую дизайн-систему и API-клиент. Когда держать их в одном репозитории с pub workspace, а когда в отдельных?

Держите их в одном репозитории с **pub workspace**, когда приложения и пакеты меняются вместе: ломающее изменение API-клиента и его исправление во всех трёх приложениях попадают в один pull request. Отдельные репозитории подходят пакетам со своими владельцами и своим циклом релизов.

[Полный ответ →](https://irbisa.com/ru/topic/flutter-git-workflow/#q-75818)
