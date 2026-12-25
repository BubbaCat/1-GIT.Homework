# 📗 Домашнее задание №2 по Git: полный цикл работы с репозиторием

**Дедлайн: 18.12.2026 12:00 по МСК**
**Сдавать: ссылка на репозиторий в форме →** https://docs.google.com/forms/d/1xOlVxM3pKG3Xw9HMJLegN-TVomY5GfAc3gazjAY2T-0

---

## Зачем?

Это задание поможет вам освоить основные команды Git, работу с ветками, слиянием, rebase, конфликтами и другими важными аспектами системы контроля версий. Это то, чем вы будете пользоваться каждый день в реальной работе.

## Что делать?

Попробуйте делать задания, **не подсматривая в команды**! Сначала прочитайте, ЧТО нужно сделать, и попробуйте сами. Если совсем тяжело — погуглите или спросите нейросеть. Не получилось — смотрите подсказки. Скопировали команду — обязательно разберите, что она делает.

---

# Часть 1. База (задания 1–14)

## 🔹 1. Регистрация на GitHub/GitLab

**Зачем?** GitHub — «облако» для git-репозиториев и ваша витрина для будущих работодателей.

**Что сделать:**
- Если у вас ещё нет аккаунта, зарегистрируйтесь на GitHub или GitLab.
- Запомните логин и пароль (или настройте SSH-ключи для удобства — по желанию).

## 🔹 2. Создание репозитория

**Что сделать:**
1. На GitHub нажмите **New repository**.
2. Укажите имя: `git-practice`.
3. Выберите **Public** (репозиторий будет виден всем).
4. НЕ добавляйте `.gitignore` и `LICENSE` — создадим их вручную.
5. Нажмите **Create repository**.

> ⚠️ **ВАЖНО: обязательно проверьте, что репозиторий публичный** — преподаватель должен уметь его открыть и оставить issue.

## 🔹 3. Клонирование и настройка

**Зачем?** `clone` — способ забрать удалённый репозиторий к себе. Вы будете делать это на каждой новой работе.

**Что сделать** (каждая команда — на своей строке):

```bash
git clone https://github.com/ваш-логин/git-practice.git
cd git-practice
git config --global user.name "Ваше Имя"
git config --global user.email "ваш@email.com"
```

## 🔹 4. Создание веток

**Зачем?** Одна задача — одна ветка. `main` всегда рабочая, эксперименты — в `feature/...`.

**Что сделать:**

Ветка `main` уже существует после клонирования — проверьте: `git branch`. Затем создайте первый коммит:

```bash
echo "# Git Practice" > README.md
git add README.md
git commit -m "Initial commit"
```

*(или создайте файл руками в редакторе)*

Создайте ветку `feature/add-login` и добавьте в неё страницу логина:

```bash
git checkout -b feature/add-login
echo "<h1>Login Page</h1>" > login.html
git add login.html
git commit -m "Add login page"
```

## 🔹 5. Работа с коммитами

**Что сделать:**

В той же ветке создайте ещё один файл и посмотрите историю:

```bash
echo "function validate() { ... }" > script.js
git add script.js
git commit -m "Add login validation script"
git log --oneline --graph
```

Скриншот логов приложите в репозиторий (файл `git-log.png`):

```bash
git add git-log.png
git commit -m "Add git log screenshot"
```

## 🔹 6. Слияние веток (Merge)

**Зачем?** Закончив задачу в ветке, вы вливаете её в main.

**Что сделать:**

```bash
git checkout main
git merge feature/add-login
```

Убедитесь, что файлы появились в main: `ls` (или посмотрите в редакторе/проводнике).

## 🔹 7. Rebase ветки

**Зачем?** `rebase` переносит ваши коммиты на вершину чужой ветки — история получается линейной и чистой.

**Что сделать:**

Создайте ветку и измените страницу логина:

```bash
git checkout -b feature/rebased
echo "<h1>New Login Page</h1>" > login.html
git add login.html
git commit -m "Update login page"
```

Теперь переключитесь на main и сделайте там коммит, **чтобы ветки разошлись**:

```bash
git checkout main
echo "<footer>© 2026</footer>" > footer.html
git add footer.html
git commit -m "Add footer"
```

Вернитесь в свою ветку и перебазируйте её на main:

```bash
git checkout feature/rebased
git rebase main
```

Если будут конфликты — разрешите их.

## 🔹 8. Создание и решение конфликта

**Зачем?** Конфликт — не ошибка, а вопрос git: «обе ветки поменяли одно место — какая версия правильная?» Умение разрешать конфликты — ключевой навык командной работы.

**Что сделать:**

Измените `login.html` в main:

```bash
git checkout main
echo "<h1>Main Login Page</h1>" > login.html
git add login.html
git commit -m "Change login in main"
```

И ту же строку — в ветке:

```bash
git checkout feature/rebased
echo "<h1>Rebased Login Page</h1>" > login.html
git add login.html
git commit -m "Change login in rebased"
```

Слейте ветку в main — будет конфликт:

```bash
git checkout main
git merge feature/rebased
```

Откройте `login.html`, удалите служебные метки `<<<<<<<` / `=======` / `>>>>>>>`, оставьте нужную версию, затем:

```bash
git add login.html
git commit -m "Resolve merge conflict"
```

## 🔹 9. Cherry-pick коммита

**Зачем?** В другой ветке есть полезный фикс, а вся ветка вам не нужна. `cherry-pick` забирает один конкретный коммит.

**Что сделать:**

```bash
git log --oneline --all        # найдите хэш нужного коммита
git checkout -b feature/cherry
git cherry-pick <хэш-коммита>
```

## 🔹 10. Откат коммитов

**Что сделать:**

Откатите последний коммит, сохранив изменения в файлах:

```bash
git reset --soft HEAD~1
```

Или полностью откатитесь к прошлому состоянию:

```bash
git reset --hard HEAD~1
```

> ⚠️ **ОСТОРОЖНО:** `reset --hard` безвозвратно удаляет изменения последнего коммита. Перед выполнением убедитесь, что вам действительно это нужно. Спасти ситуацию поможет [Oh Shit, Git!?!](https://ohshitgit.com/).
>
> Совет: выполните сначала `--soft`, посмотрите на `git status`, и только потом решайте, нужен ли вам `--hard`.

## 🔹 11. Откат изменений в файле

**Что сделать:**

Измените `script.js`, но НЕ коммитьте. Верните файл к последнему закоммиченному состоянию:

```bash
git restore script.js
```

> ⚠️ Незакоммиченные изменения при этом пропадут — проверьте себя через `git diff` перед откатом.

## 🔹 12. Работа с .gitignore

**Зачем?** Пароли, ключи и служебный мусор не должны попадать в репозиторий.

**Что сделать:**

Создайте файл `.env` с «секретом»:

```bash
echo "API_KEY=super_secret_123" > .env
git status        # git видит файл .env
```

Создайте `.gitignore` и добавьте туда `.env`:

```bash
echo ".env" > .gitignore
git status        # .env больше не отслеживается!
git add .gitignore
git commit -m "Add .gitignore: exclude secrets"
```

## 🔹 13. Пуш в удалённый репозиторий

**Что сделать:**

Загрузите все ветки на GitHub:

```bash
git push origin --all
```

Откройте репозиторий в браузере и проверьте, что есть ветки `main`, `feature/add-login`, `feature/rebased` и `feature/cherry`.

## 🔹 14. Финальная проверка

**Что сделать:**

Выполните и сделайте скриншот результата:

```bash
git log --oneline --graph --all
```

Приложите скриншот в репозиторий (файл `final-graph.png`) и запушьте:

```bash
git add final-graph.png
git commit -m "Add final git graph screenshot"
git push
```

> Этот скриншот — ваше «доказательство» выполнения всего задания. Преподаватель будет проверять по нему.

---

# Часть 2. 🔸 Продвинутый уровень (задания 15–19)

Необязательно, но очень полезно. Не бойтесь экспериментировать — сломать Git почти невозможно!

## 🔸 15. Git Stash — «спрятать» незаконченную работу

**Зачем?** Вы начали что-то делать, но нужно срочно переключиться на другую ветку. Коммитить незаконченный код не хочется — тут помогает stash.

**Что сделать:**

Начните редактировать `script.js` — добавьте новую функцию, но не коммитьте. Спрячьте изменения:

```bash
git stash
git status        # рабочая директория чистая!
```

Переключитесь на другую ветку, сделайте там что-нибудь полезное (например, исправьте опечатку в `README.md`), закоммитьте. Вернитесь и достаньте спрятанное:

```bash
git checkout main
# ...правка README.md...
git add README.md
git commit -m "Fix typo in README"
git checkout feature/add-login
git stash pop
git add script.js
git commit -m "Add new validation function"
git push
```

## 🔸 16. Amend — исправление последнего коммита

**Зачем?** Опечатка в сообщении или забытый файл? Не нужен новый коммит — можно исправить последний.

**Что сделать:**

```bash
echo "# Helpers" > helpers.js
git add helpers.js
git commit -m "Addd heleprs file"
git commit --amend -m "Add helpers file"
git log --oneline
```

Убедитесь: сообщение изменилось, а коммит остался один.

## 🔸 17. Revert — безопасная отмена коммита

**Зачем?** В отличие от `reset`, `revert` не переписывает историю — он создаёт новый коммит, отменяющий старый. Это безопасно для общих веток.

**Что сделать:**

```bash
echo "print('temporary')" > temp.py
git add temp.py
git commit -m "Add temporary file"
git revert HEAD
```

Проверьте историю: появился новый коммит, отменяющий предыдущий. Файл `temp.py` исчез, но вся история сохранена. Запушьте.

## 🔸 18. Теги и SemVer — отмечаем релизы

**Зачем?** Теги помечают релизы. SemVer — стандарт версий: MAJOR.MINOR.PATCH (например, v1.2.3).

**Что сделать:**

Пометьте текущее состояние тегом:

```bash
git tag -a v1.0.0 -m "Release 1.0.0: basic project with login"
```

Внесите небольшое изменение (исправьте опечатку, обновите README), закоммитьте и создайте второй тег:

```bash
git tag -a v1.0.1 -m "Patch 1.0.1: minor fixes"
git push origin --tags
```

Откройте на GitHub вкладку **Releases** — ваши теги должны появиться там.

## 🔸 19. Pull Request — командная работа 🏆

**Зачем?** В реальных проектах код не пушат напрямую в main. Вместо этого создают Pull Request, чтобы команда посмотрела изменения и оставила комментарии.

**Что сделать:**

1. Попросите у одногруппника ссылку на его репозиторий.
2. Нажмите **Fork** в правом верхнем углу — копия репозитория появится у вас.
3. Клонируйте свой форк:

```bash
git clone https://github.com/ваш-логин/имя-репозитория.git
cd имя-репозитория
git checkout -b improvement/better-readme
# внесите улучшение: исправьте баг, добавьте функцию или улучшите README
git add .
git commit -m "Improve README: add project description"
git push origin improvement/better-readme
```

4. На GitHub нажмите **New Pull Request** в своём форке и создайте PR в репозиторий одногруппника.
5. Дождитесь комментария или принятия вашего PR.

> 💡 **Если не с кем догововриться** — сделайте PR в учебный репозиторий преподавателя: https://github.com/BubbaCat/1-GIT.Homework. И попросите одногруппника сделать PR к вам: принять чужой PR — тоже часть задания.

---

# Как сдать

1. Убедитесь, что все ветки и теги запушены на GitHub.
2. Проверьте, что репозиторий публичный.
3. Пришлите ссылку на репозиторий в форму: https://docs.google.com/forms/d/1xOlVxM3pKG3Xw9HMJLegN-TVomY5GfAc3gazjAY2T-0/edit.

**Дедлайн: [укажите дату] 12:00 по МСК**

> **ВАЖНО:** вы можете делать и сверх задания — не бойтесь практиковаться и ошибаться!

---

# 🆘 Если застрял

| Проблема | Что делать |
|---|---|
| `fatal: not a git repository` | Терминал не в той папке: `cd` в папку проекта |
| `nothing to commit` | Забыли `git add` — сначала добавить, потом коммитить |
| `push` отклонён (rejected) | Сначала `git pull`, потом `git push` |
| Push просит пароль | GitHub принимает не пароль, а Personal Access Token (Settings → Developer settings) |
| При испугал конфликт | Файл с метками `<<<<<<<` — это нормально: правите вручную → `git add` → `git commit` |
| Совсем всё сломалось | [Oh Shit, Git!?!](https://ohshitgit.com/) — там решение почти любой беды |

# 📚 Полезные ресурсы

- [Learn Git Branching](https://learngitbranching.js.org) — интерактивный тренажёр (очень рекомендуем пройти перед выполнением ДЗ)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf) — шпаргалка по командам
- [Oh Shit, Git!?!](https://ohshitgit.com/) — что делать, если что-то пошло не так

## Improvements

- Improved project documentation.
- Added additional information for contributors.
