# Daemon TV Backgrounds

[English](#english) · [Русский](#russian) · [Daemon TV](https://github.com/onehappydaemon/daemon-tv)

<a id="english"></a>

## English

This repository supplies app backgrounds for the **Home** tab in Daemon TV. The launcher reads `backgrounds.json` from `main` and looks up images by Android package ID. When an app has several backgrounds, Daemon TV picks one on selection and avoids showing the previous image if another is available.

### Add or remove a background

1. Find the Android package ID. YouTube for Android TV uses `com.google.android.youtube.tv`.
2. Put a JPG, PNG or WebP image of at most 12 MiB in `backgrounds/<package-id>/`. Use a UUID as the filename. Landscape 16:9 images fit a TV screen well.
3. Add the image's relative path to the list for that package in `backgrounds.json` and commit the image and catalog change together. Use another UUID when replacing an image.
4. To remove a background, delete the file and its catalog entry in the same commit.

Example catalog entry:

```json
{
  "com.google.android.youtube.tv": [
    "backgrounds/com.google.android.youtube.tv/8b09617b-b8eb-48d5-9a38-9503f138a285.png"
  ]
}
```

While a Home banner is selected and the TV is online, Daemon TV refreshes the catalog about every 30 seconds. During a temporary outage, previously cached images can still appear. After reading an updated catalog, the launcher removes backgrounds that it no longer lists.

<a id="russian"></a>

## Русский

Здесь хранятся фоны приложений для вкладки **Главная** в Daemon TV. Лаунчер читает `backgrounds.json` из ветки `main` и находит изображения по имени пакета Android. Если фонов несколько, Daemon TV выбирает один при наведении на баннер и пропускает предыдущий, когда доступен другой.

### Добавление и удаление фонов

1. Узнайте имя пакета. Для YouTube на Android TV это `com.google.android.youtube.tv`.
2. Поместите JPG, PNG или WebP размером до 12 МиБ в `backgrounds/<имя-пакета>/`. Назовите файл UUID. Для экрана телевизора хорошо подходят горизонтальные изображения 16:9.
3. Добавьте относительный путь в список нужного пакета в `backgrounds.json` и закоммитьте оба изменения вместе. При замене изображения используйте новый UUID.
4. Чтобы убрать фон, удалите изображение и его запись в каталоге в одном коммите.

Пока на главной выбран баннер и телевизор онлайн, Daemon TV проверяет каталог примерно каждые 30 секунд. Если сеть временно недоступна, отображаются сохранённые изображения. После успешного обновления каталога лаунчер удаляет из кеша исключённые фоны.
