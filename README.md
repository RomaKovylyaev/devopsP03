# П03. Системы контроля версий на примере Git

Практическая работа №3 по курсу DevOps: настройка Git и SSH-доступа к GitHub, базовые команды (`init`, `clone`, `add`, `commit`, `pull`, `push`), моделирование и ручное разрешение конфликта слияния, работа с ветками (`FEAT-123`) и проверка истории коммитов.

## 1. Настройка Git и SSH-подключения к GitHub

На виртуальной машине Ubuntu заданы глобальные параметры пользователя, имя основной ветки по умолчанию и стратегия слияния при `git pull`:

```bash
git config --global user.name "Roman Kovylyaev"
git config --global user.email "mister.cowilaev@gmail.com"
git config --global pull.rebase false
```

Для работы с GitHub по SSH используется ключ `~/.ssh/github_ed25519` (публичная часть добавлена в профиль GitHub `RomaKovylyaev`). Проверка конфигурации и подключения `ssh -T git@github.com`:

![Настройки Git и проверка SSH](screenshots/01_git_config_and_ssh.png)

## 2. Подготовка репозитория и удалённое изменение на GitHub

Локальный репозиторий привязан к удалённому `git@github.com:RomaKovylyaev/devopsP03.git`. Чтобы смоделировать конфликт слияния, в файле `README.md` на основной ветке `main` сначала была подготовлена секция `## Tests`.

Затем через веб-редактор GitHub в ветку `main` был добавлен текст `Hello, Remote World!` (коммит `remote hello`, `8b8b75c`):

![Редактирование README.md в веб-редакторе GitHub](screenshots/02_github_remote_edit.png)

## 3. Воспроизведение конфликта слияния (`git push` -> `git pull`)

Без предварительного получения изменений с сервера локально на ВМ в тот же участок `README.md` была дописана строка `Hello, Local World!` и зафиксирован коммит `local hello` (`3423cf1`).

При попытке отправить изменения командой `git push` сервер отклонил отправку (`! [rejected] main -> main (fetch first)`), так как в удалённой ветке уже есть новый коммит. После запуска `git pull` Git скачал коммит `8b8b75c` и остановил слияние из-за конфликта содержимого в `README.md`:

![Отклонение git push и конфликт при git pull](screenshots/03_push_rejected_pull_conflict.png)

Команда `git status` показывает незавершённое слияние и файл `README.md` в состоянии `both modified` (`оба изменены`), а внутри файла добавлены маркеры конфликта (`<<<<<<< HEAD`, `=======`, `>>>>>>> 8b8b75c...`):

![Статус репозитория и маркеры конфликта в README.md](screenshots/04_conflict_status_and_markers.png)

## 4. Разрешение конфликта и отправка на сервер

Маркеры конфликта удалены вручную, в файле объединены обе правки (`Hello, Local and Remote Worlds!`). После этого изменения добавлены в индекс (`git add README.md`), зафиксированы коммитом `resolve merge conflict` (`02e15f5`) и успешно отправлены на GitHub командой `git push`:

![Разрешение конфликта и отправка коммита](screenshots/05_conflict_resolved_push.png)

## 5. Создание ветки `FEAT-123` и проверка на GitHub

Для разработки новой фичи от текущей ветки `main` создана и сразу переключена новая ветка `FEAT-123`:

```bash
git checkout -b FEAT-123
echo "New feature" >> README.md
git commit -am "feat: 123"
git push -u origin FEAT-123
```

![Создание ветки FEAT-123 и отправка на GitHub](screenshots/06_feature_branch_push.png)

На GitHub отобразились обе ветки (`main` и `FEAT-123`), статус `This branch is 1 commit ahead of main` и добавленная строка `New feature` в `README.md`:

![Ветка FEAT-123 в веб-интерфейсе GitHub](screenshots/07_github_feat123_branch.png)

## 6. Слияние `FEAT-123` в `main` и граф истории

После переключения обратно на `main` ветка `FEAT-123` влита в основную ветку без fast-forward (`git merge --no-ff FEAT-123`), изменения отправлены на сервер (`git push`). Финальный граф коммитов проверен командой `git log --oneline --graph --all --decorate -n 12`:

![Слияние ветки FEAT-123 и граф коммитов](screenshots/08_merge_and_git_graph.png)
