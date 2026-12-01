<img src="demo/icon.png" alt="alt text" style="max-width: 96px; display: inline-block; vertical-align: middle;"> 
<span style="display: inline-block; vertical-align: middle; margin-left: 10px;">
    <h1>The Deck</h1>
</span>

<b>🕹️ Агрегатор мобильных многопользовательских оффлайн-карточных игр </b>
<b>👨‍💻 Написан 💯 на Dart и Flutter </b>

<i>Вдохновение для создания "The Deck" возникло из ситуации, которую многие из нас переживали. Представьте: вы собираетесь с друзьями на игровую вечеринку и вдруг понимаете, что ни у кого нет нужных карт. Раздражает, не так ли? Эта дилемма породила идею использовать технологии для создания решения.</i>

<p align="center">
  <img src="demo/6.jpg" alt="alt text" style="max-width: 600px">
</p>

Основная цель "The Deck" — предоставить удобную и кооперативную цифровую игровую среду для классических игр, в которые обычно играли картами на бумаге. Одной из выдающихся особенностей "The Deck" является уникальная способность назначать одно устройство в качестве "стола" (он же колода). Поместив это устройство в центр группы, все игроки могут видеть состояние карт в реальном времени. Это добавляет новый уровень погружения, делая игру по-настоящему увлекательным опытом.

<p align="center">
  <img src="demo/2.jpg" alt="alt text" style="max-width: 600px;">
</p>

## Игровой процесс

1. Выберите игру 📚
2. Подключитесь к комнате
3. Начните игру

<table>
  <tr>
    <td><img src="demo/3.jpg" alt="Image 3" style="max-width: 400px;"></td>
    <td><img src="demo/4.jpg" alt="Image 4" style="max-width: 400px;"></td>
    <td><img src="demo/5.jpg" alt="Image 5" style="max-width: 400px;"></td>
  </tr>
</table>

## Подробнее

* <b>⚙️ Как это работает 👀:</b> 
    * [Dev.to](https://dev.to/ilbets/game-night-just-got-a-digital-upgrade-the-deck-67p)
    * [Medium](https://medium.com/@igorsteblii/game-night-just-got-a-digital-upgrade-the-deck-unique-cooperative-game-simulator-98e9db13c0f6)
    * Диаграммы PlantUML здесь — [/documentation](documentation)

### Прочее

* [Личный блог: Game Night Just Got a Digital Upgrade: The Deck](https://igorsteblii.com/thedeck/)* 
* [getthedeck.com](https://getthedeck.com/)
* [ProductHunt](https://www.producthunt.com/products/the-deck#the-deck)
* [Hacker News](https://news.ycombinator.com/item?id=42983699)
* [Reddit](https://www.reddit.com/user/ilbets/comments/147hkbc/the_deck_game_night_just_got_a_digital_upgrade/)

* 🍎 [App Store](https://apps.apple.com/us/app/the-deck-play/id6448377728)
* 🤖 [Play Store](https://play.google.com/store/apps/details?id=com.thedeck.app)
    * [Play Store (веб)](https://play.google.com/apps/testing/com.thedeck.app)

## Участие в разработке

Приветствуется участие в разработке 🤝

<b>Если вы внесли вклад и создали новую игру, напишите мне, если хотите, чтобы она была опубликована в магазинах приложений.</b>
me@getthedeck.com

# Flutter

## Настройка

[Используйте FVM для управления версией Flutter SDK](https://fvm.app/docs/guides/faq/)

* Установите `fvm` через `brew`
* Настройте версию Flutter из pubspec `fvm use x.y.z`
    * Версия указана здесь: [fvmrc](.fvmrc)
* Запуск через `fvm flutter run`

## MR / Pull Request

Соглашение об именовании: начинайте описание коммита с:

* (FEAT) — новая функциональность
* (FIX) — исправление бага
* (CHORE) — рефакторинг, обновление зависимостей и т.д.
* (TEST) — тесты

## Релиз

### Android

* Для релиза в App Store ⭐️
    * `fvm flutter build appbundle --release`
* Fat APK со всеми ABI
    * `fvm flutter build apk --release`
    * Загрузите файл в Play Store
* Для тестирования split-abi APK
    * `fvm flutter build apk --release --split-per-abi`

### iOS

* Архив для загрузки в App Store ⭐️
    * `fvm flutter build ipa --release`
    * Откройте файл в Xcode, проверьте и загрузите
* IPA-файл для перетаскивания на iPhone:
    * `fvm flutter build ipa --release --export-options-plist="/Users/igor.steblii/Projects/foundation_tone/ft_fe/build/ios/archive/Runner.xcarchive/Info.plist"`

## Частые ошибки

* Если VS Code выдает ошибку об отсутствии Cocoapods:
* * `fvm flutter clean` + `fvm flutter pub get` + перезагрузите VSCode

* Для ошибки `normalize': Unicode Normalization not appropriate for ASCII-8BIT (Encoding::CompatibilityError)`
* Выполните: `export LC_ALL=en_US.UTF-8`

* При неверной локали: `export LANG="en_US.UTF-8"`
* Выполните `locale`, если где-то стоит `C`, выполните `export LC_ALL=en_US.UTF-8`

* Если скрипт `flutterfire` падает с `"unhandle JSON exception"`
* Скачайте json/plist из Firebase и обновите в соответствующих папках (https://github.com/invertase/flutterfire_cli/issues/30)

* iOS-устройство требует разрешение на доступ к локальной сети, которое нельзя получить из кода. Чтобы эмулировать запрос, используйте локальный IP-адрес
* Другой способ — добавить разрешение в `Info.plist` для запроса при запуске приложения:
* * `<key>NSLocalNetworkUsageDescription</key>`
* * `<string>Access to the local network required to create and connect to game rooms</string>`

* При ошибке `Error when reading 'lib/objectbox.g.dart': No such file or directory`
* * Выполните: `fvm flutter pub run build_runner watch --delete-conflicting-outputs`

# Инструменты

Для генерации нового шаблона `Redux` см. [scripts](scripts)

# Лицензия

Этот проект лицензирован на условиях лицензии `MIT`
