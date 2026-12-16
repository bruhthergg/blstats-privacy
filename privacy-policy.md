---
title: BeatLeader Stats — Privacy Policy
permalink: /privacy-policy
---

# Политика конфиденциальности / Privacy Policy

**BeatLeader Stats** (Android, пакет `io.github.nahaichukplaton.blstats`)  
Дата вступления в силу / Effective date: **17.12.2026 / December 17, 2026**  
Контакт / Contact: **cozylightdev@gmail.com**  
Проект / Project: [github.com/CacaoExe/beatleader-stats](https://github.com/CacaoExe/beatleader-stats)


---

## Русский

### Коротко

BeatLeader Stats — неофициальное приложение для просмотра публичной статистики игроков Beat Saber
из сервиса BeatLeader. В приложении нет регистрации и входа в аккаунт, нет рекламы, аналитики и
отчётов о сбоях. У разработчиков нет своего сервера: нам приложение ничего не передаёт. Чтобы показать
статистику, оно обращается к BeatLeader и BeatSaver и отправляет им то, что перечислено ниже.

Приложение не связано с BeatLeader, BeatSaver и Beat Games.

### Какие данные приложение хранит на устройстве

- **Ваш выбор игроков**: ID закреплённого профиля («My profile»), закреплённой пары для сравнения и игроков,
  выбранных в виджетах. Это публичные ID BeatLeader, которые вы выбрали сами.
- **Настройки**: цвета, форма кнопок, сортировки и фильтры, уведомления и вид каждого виджета.
- **Служебные отметки**: когда была последняя проверка, какие скоры ваших подписок приложение уже видело,
  когда вы открывали историю уведомлений.
- **Кэш публичных данных**: профили игроков, их скоры и награды, список ваших подписок в BeatLeader,
  сведения о картах и точка превью карты. Кэш нужен, чтобы показывать последние данные без сети.
- **История уведомлений**: найденные скоры игроков, на которых вы подписаны, и ваш результат, если его
  побили. Срока хранения у неё нет, она лежит, пока вы её не очистите.
- **Кэш HTTP и кэш картинок** (аватары, обложки карт).
- **Данные встроенного просмотрщика реплеев**: сайт `replay.beatleader.com` открывается внутри
  приложения и может сохранять свои настройки и файлы cookie в хранилище WebView.

Всё это лежит только в хранилище приложения на вашем устройстве. В резервные копии Android эти данные
не попадают (резервное копирование для приложения отключено).

### Какие данные уходят в сеть и кому

Приложение обращается напрямую к сторонним сервисам, чтобы получить публичные данные:

| Сервис | Зачем | Что передаётся |
|---|---|---|
| BeatLeader (`api.beatleader.com`, `cdn.scorestats.beatleader.xyz`) | профили, скоры, история, статистика скора | текст поиска, ID закреплённого профиля, ID игроков, скоров, карт и кланов, которые вы открываете |
| BeatSaver (`api.beatsaver.com` и его CDN) | сведения о карте, обложка, архив карты для чтения точки превью | hash карты |
| Просмотрщик реплеев BeatLeader (`replay.beatleader.com`) | показ реплея | ID скора; дальше сайт работает как обычная веб-страница и сам загружает нужные ему данные |
| Серверы с аватарами и обложками | картинки | адрес картинки |

Как и при любом обращении в интернет, эти сервисы видят ваш IP-адрес и техническую информацию
запроса. Запросы данных подписаны заголовком `User-Agent: BeatLeaderStatsAndroid/<версия>`; картинки
загружаются со стандартным заголовком сетевой библиотеки, а встроенный просмотрщик реплеев использует
обычный заголовок системного WebView. Все запросы приложения идут по HTTPS. Как эти сервисы обрабатывают такие сведения, описано в их собственных политиках. Мы этими
сведениями не располагаем.

Кнопка «Поделиться» (Share score) открывает системное меню Android. Текст о скоре получает только то приложение,
которое вы в нём выберете.

### Фоновые проверки

Если вы включили уведомления или поставили виджет, приложение примерно раз в час само обращается к
BeatLeader, даже когда оно закрыто. Если стоит виджет, проверка запускается ещё и сразу: когда вы
добавили или настроили его, обновили его кнопкой, сменили закреплённый профиль или пару.

Для виджетов приложение запрашивает профили, аватары и последние скоры игроков, которых они показывают.
Для уведомлений — список подписок закреплённого профиля, новые и лучшие скоры этих игроков и ваш скор на
той же карте, чтобы сравнить результаты. Уведомления создаёт само приложение на устройстве, без сервера
рассылки.

Уведомления по умолчанию выключены. Если выключить их и убрать виджеты, фоновые проверки прекратятся.

### Разрешения

| Разрешение | Зачем |
|---|---|
| Интернет и состояние сети | загружать данные; проверять в фоне, только когда есть сеть |
| Уведомления (Android 13+) | показывать уведомления; приложение спрашивает, когда вы их включаете |
| Запуск после перезагрузки, работа при выключенном экране, фоновая служба | их добавляет системная библиотека WorkManager, чтобы фоновые проверки шли по расписанию |

### Чего приложение не делает

- не запрашивает доступ к контактам, местоположению, файлам, камере и микрофону;
- не читает идентификаторы устройства и рекламный ID;
- не содержит рекламы, аналитики и сторонних SDK для отслеживания;
- не продаёт данные и не передаёт их никому, кроме сервисов из таблицы выше.

### Как удалить данные

- Открепить «My profile» можно на экране профиля, а сравнение — на экране Compare.
- «Settings → Storage → Cache → Clear» удаляет кэш публичных данных, HTTP-кэш, картинки и кэш просмотрщика
  реплеев. Закреплённые игроки, настройки, служебные отметки и история уведомлений при этом остаются.
- «Notifications → Clear all» удаляет историю уведомлений.
- Всё сразу, включая cookie просмотрщика, удаляется в настройках Android: «Приложения → BeatLeader Stats →
  Хранилище → Очистить данные», либо при удалении приложения.

Удалить или изменить сами публичные данные игрока (профиль, скоры, реплеи) можно только в сервисе
BeatLeader: приложение их лишь показывает.

### Дети

Приложение не предназначено специально для детей. Имя, возраст и контакты оно ни у кого не спрашивает.

### Изменения политики

Если политика изменится, новая версия появится по этой же ссылке с новой датой вступления в силу.

### Контакты

Вопросы о политике: **cozylightdev@gmail.com**.

---

## English

### Summary

BeatLeader Stats is an unofficial app for viewing public Beat Saber player statistics from the
BeatLeader service. The app has no sign-up or sign-in, no ads, no analytics and no crash reporting.
The developers run no server of their own: the app sends nothing to us. To show statistics it contacts
BeatLeader and BeatSaver and sends them what is listed below.

The app is not affiliated with BeatLeader, BeatSaver or Beat Games.

### Data the app stores on your device

- **The players you chose**: the IDs of your pinned profile ("My profile"), of the pinned comparison pair and
  of the players selected in widgets. These are public BeatLeader IDs that you picked yourself.
- **Settings**: colours, button shape, sort orders and filters, notifications and the look of each widget.
- **Service marks**: when the last check ran, which scores of the players you follow the app has already
  seen, and when you last opened the notification history.
- **A cache of public data**: player profiles, their scores and awards, the list of players you follow on
  BeatLeader, map details and the map preview point. The cache lets the app show the latest data offline.
- **Notification history**: the scores found for the players you follow, and your own result if it was
  beaten. It has no expiry and stays until you clear it.
- **HTTP cache and image cache** (avatars, map covers).
- **Data of the embedded replay viewer**: the `replay.beatleader.com` website opens inside the app and
  may keep its own settings and cookies in the WebView storage.

All of this stays in the app's storage on your device. It is not included in Android backups
(backup is disabled for the app).

### Data sent over the network, and to whom

The app talks directly to third-party services to fetch public data:

| Service | Purpose | What is sent |
|---|---|---|
| BeatLeader (`api.beatleader.com`, `cdn.scorestats.beatleader.xyz`) | profiles, scores, history, score statistics | your search text, the ID of your pinned profile, IDs of the players, scores, maps and clans you open |
| BeatSaver (`api.beatsaver.com` and its CDN) | map details, cover, the map archive used to read the preview point | map hash |
| BeatLeader replay viewer (`replay.beatleader.com`) | showing a replay | score ID; after that the site works as a regular web page and loads what it needs |
| Avatar and cover hosts | images | image address |

As with any internet request, these services see your IP address and technical request details.
Data requests carry the header `User-Agent: BeatLeaderStatsAndroid/<version>`; images are loaded with the
default header of the network library, and the embedded replay viewer uses the regular system WebView
header. All requests made by the app use HTTPS. How these services handle
such information is described in their own policies. We do not have access to it.

The "Share score" button opens the Android share menu. Only the app you pick there receives the text about
the score.

### Background checks

If you turn on notifications or add a widget, the app contacts BeatLeader on its own about once an hour,
even when it is closed. If a widget is placed, a check also runs right away when you add or configure it,
refresh it with its button, or change the pinned profile or pair.

For widgets the app requests the profiles, avatars and latest scores of the players they show. For
notifications it requests the list of players your pinned profile follows, their new and top scores, and
your score on the same map to compare the results. Notifications are created by the app on your device;
there is no push server.

Notifications are off by default. If you turn them off and remove the widgets, background checks stop.

### Permissions

| Permission | Purpose |
|---|---|
| Internet and network state | loading data; running background checks only when there is a connection |
| Notifications (Android 13+) | showing notifications; the app asks when you turn them on |
| Start after reboot, work with the screen off, foreground service | added by the WorkManager system library so that background checks run on schedule |

### What the app does not do

- it does not request access to contacts, location, files, camera or microphone;
- it does not read device identifiers or the advertising ID;
- it contains no ads, analytics or third-party tracking SDKs;
- it does not sell data and shares it with no one except the services in the table above.

### How to delete your data

- You can unpin "My profile" on the profile screen and the comparison on the Compare screen.
- "Settings → Storage → Cache → Clear" removes the cache of public data, the HTTP cache, images and the replay
  viewer cache. Pinned players, settings, service marks and the notification history stay.
- "Notifications → Clear all" removes the notification history.
- Everything at once, including the viewer's cookies, is removed in Android settings: "Apps → BeatLeader
  Stats → Storage → Clear data", or by uninstalling the app.

The public player data itself (profile, scores, replays) can only be changed or removed in the
BeatLeader service: the app merely displays it.

### Children

The app is not directed at children. It does not ask anyone for a name, age or contact details.

### Changes to this policy

If the policy changes, the new version will be published at the same link with a new effective date.

### Contact

Questions about this policy: **cozylightdev@gmail.com**.
