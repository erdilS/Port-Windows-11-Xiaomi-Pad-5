<img align="right" src="https://raw.githubusercontent.com/erdilS/Port-Windows-11-Xiaomi-Pad-5/main/nabu.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 5">


# Windows на Xiaomi Pad 5

## Переустановка
Если текущая версия Windows не подходит или была испорчена, вероятно, вам поможет переустановка Windows, благо это довольно простой процесс.

> [!WARNING]
> Совершенно очевидно, что это сотрет все ваши файлы в Windows. Если вы хотите создать резервную копию ваших файлов, вы можете сделать это, смонтировав Windows с помощью приложения [WOA Helper](https://github.com/erdilS/Port-Windows-11-Xiaomi-Pad-5/releases/download/dualboot/woahelper.apk) и вручную скопировав все файлы, которые вы хотите сохранить

> [!WARNING]
> Перед продолжением убедитесь, что на планшет прошит boot.img от Android. Если у вас прошит uefi.img и нет резервной копии boot.img от текущей прошивки Android, возможно, его придётся извлечь из архива с прошивкой. Для HyperOS/MIUI можно скачать готовый boot.img с root-доступом (Magisk) и встроенным TWRP для вашей версии [здесь](https://github.com/ArKT-7/nabu/releases/tag/Nabu-boot-with-twrp)

### Требования

- ```Существующие разделы для Windows и загрузки``` (*если их нет, [используйте данную инструкцию](1-partition-ru.md)*)
  
- [```Образ recovery```](https://github.com/ArKT-7/twrp_device_xiaomi_nabu/releases/tag/mod-win)
  
- [```Android platform tools```](troubleshooting-ru.md#adb-fastboot-not-recognized-ru)

### Перезагрузите планшет в **fastboot**
- Загрузите планшет в **fastboot**, удерживая кнопку **громкости вниз** во время перезагрузки

- Подключите его к ПК/ноутбуку с помощью кабеля

### Запустите recovery для форматирования разделов

```cmd
fastboot boot путь/к/recovery.img
```

### Создайте резервную копию boot.img
> [!NOTE]
> Выполните эту команду в **командной строке (CMD)**. В PowerShell она не работает.
```cmd
adb shell "dd if=/dev/block/platform/soc/1d84000.ufshc/by-name/boot$(getprop ro.boot.slot_suffix) of=/tmp/rooted_boot.img" && adb pull /tmp/rooted_boot.img
```

### Форматирование разделов
> Если он попросит запустить его ещё раз, то так и сделайте
```cmd
adb shell format
```


### [Следующий шаг: Установка Windows](/guide/Russian/3-install-ru.md#запустите-msc)
