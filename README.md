# Password Kanban

**English first · Русский ниже**

## English

### 1. Open and unlock your vault

Click the Password Kanban key icon in the left ribbon to open the board. It stays closed when Obsidian starts. The first time you open it, choose a master password of at least 12 characters. You will need it each time you unlock the database; it is not stored, and it cannot be recovered if you forget it.

### 2. Add and manage cards

In the category you want, click **+ Add account**. Give the card a title, then fill in or rename its fields. Add, remove, and reorder fields in the editor; new cards start with Website, Username, Password, and Notes fields. Save your changes when you are done. Press Enter in a multi-line field to add a line, or use **Ctrl/Cmd+Enter** to save with a hardware keyboard.

Use **+ Add category** to create a column, and the pencil in its header to rename it. Click a card title to expand it, or use the pencil button to edit it. Search matches card titles and field values while the database is unlocked. Drag cards, columns, and fields by their grips to move or reorder them; clear the search before dragging a card. On Android, press and hold a grip briefly before dragging.

Fields named with “password” or “пароль” are masked by default. Reveal them when needed, or use the **Generate** button shown for those fields. Copy a value with its copy button; copied text stays on your clipboard until you replace or clear it yourself.

### 3. Sync the database between devices

The encrypted database is `.password-kanban.enc` in the vault root. To use it on another device, sync the same vault, wait for sync to finish before opening the database there, and enter the same master password. Include hidden `.obsidian` files in sync only if you also want to sync plugin settings. Keep a separate backup—sync is not a backup.

If a sync conflict is detected, the plugin leaves the main database untouched and saves a local encrypted copy in `.password-kanban-conflicts`. Restore it with the **Restore a local copy after a sync conflict** command.

### 4. Know the security limits

The database uses AES-256-GCM encryption with a key derived by PBKDF2-HMAC-SHA-256 (600,000 iterations). Passwords and card data are not written to Markdown. It locks when Obsidian loses focus or after five minutes of inactivity. To switch away from Obsidian without locking, enable **Editing mode** from the board toolbar; it disables focus-loss locking, but the database still locks after five minutes without activity (the timer resets when you interact with Obsidian). Locking discards unsaved editor changes.

The plugin has not received an independent security audit; it protects the database file at rest, but not against malware on an unlocked device. Import, export, automatic backups, and changing the master password are not supported.

## Русский

### 1. Откройте и разблокируйте хранилище

Нажмите значок-ключ Password Kanban на левой панели, чтобы открыть доску. При запуске Obsidian она остаётся закрытой. При первом открытии задайте мастер-пароль длиной не менее 12 символов. Он понадобится для разблокировки базы; мастер-пароль нигде не сохраняется, и восстановить его нельзя.

### 2. Создавайте карточки и работайте с ними

В нужной категории нажмите **+ Добавить аккаунт**. Задайте название карточки, заполните или переименуйте поля. В редакторе можно добавлять, удалять и переставлять поля; в новых карточках уже есть поля «Сайт», «Логин», «Пароль» и «Заметки». Закончив, сохраните изменения. Enter в многострочном поле добавляет новую строку, а **Ctrl/Cmd+Enter** сохраняет карточку при использовании аппаратной клавиатуры.

Нажмите **+ Добавить категорию**, чтобы создать колонку, или на значок карандаша в её заголовке, чтобы переименовать. Нажмите на название карточки, чтобы развернуть её, или на значок карандаша, чтобы изменить. Поиск работает по названиям карточек и значениям полей, пока база разблокирована. Перетаскивайте карточки, колонки и поля за ручки, чтобы перемещать или менять их порядок; перед перетаскиванием карточки очистите поиск. На Android нажмите и немного удерживайте ручку перед перетаскиванием.

Значения полей с названием, содержащим «пароль» или “password”, скрыты по умолчанию. При необходимости покажите значение или воспользуйтесь кнопкой **Генерировать**, доступной для таких полей. Кнопка копирования помещает значение в буфер обмена; оно останется там, пока вы не скопируете другое или не очистите буфер вручную.

### 3. Синхронизируйте базу между устройствами

Зашифрованная база хранится в файле `.password-kanban.enc` в корне vault. Чтобы использовать её на другом устройстве, синхронизируйте тот же vault, дождитесь завершения синхронизации и только потом открывайте базу на другом устройстве. Введите тот же мастер-пароль. Включайте скрытую папку `.obsidian` в синхронизацию, только если хотите синхронизировать также настройки плагина. Храните отдельную резервную копию: синхронизация не заменяет её.

Обнаружение конфликтов работает по возможности: если конфликт найден, плагин не перезаписывает основную базу, а сохраняет локальную зашифрованную копию в `.password-kanban-conflicts`. Восстановить её можно командой **Restore a local copy after a sync conflict**.

### 4. Учитывайте ограничения безопасности

База шифруется алгоритмом AES-256-GCM; ключ выводится с помощью PBKDF2-HMAC-SHA-256 (600 000 итераций). Пароли и данные карточек не записываются в Markdown. База блокируется при потере фокуса Obsidian или после пяти минут бездействия. Чтобы переключиться из Obsidian в другое окно без блокировки, включите **Режим редактирования** на панели доски: он отключает блокировку при потере фокуса, но база всё равно заблокируется после пяти минут бездействия (таймер обновляется при действиях в Obsidian). При блокировке несохранённые изменения редактора теряются.

Плагин не проходил независимый аудит безопасности; он защищает файл базы в закрытом состоянии, но не от вредоносных программ на разблокированном устройстве. Импорт, экспорт, автоматическое резервное копирование и смена мастер-пароля не поддерживаются.
