<img align="right" src="https://raw.githubusercontent.com/erdilS/Port-Windows-11-Xiaomi-Pad-5/main/nabu.png" width="425" alt="Windows 11 Running On A Xiaomi Pad 5">

# Запуск Windows на Xiaomi Pad 5

## Обновление драйверов

> [!NOTE]
> Эта инструкция не рекомендуется для обновления установки со старой версии драйверов. Обновление старой установки может привести к неправильной конфигурации или нестабильной работе системы.

### Требования
- [`Android platform-tools`](troubleshooting-ru.md#adb-fastboot-not-recognized-ru)

- [`Образ recovery`](https://github.com/ArKT-7/twrp_device_xiaomi_nabu/releases/tag/mod-win)

- [```DriveLetterAssigner Tool```](https://github.com/Misha803/WOA-Tools/releases/tag/DriveLetterAssigner)

- [`Образ UEFI & Драйверы`](https://github.com/remtrik-stuff/MiPad5-Windows-Releases/releases)


### Загрузитесь в recovery
> Замените `путь\к\recovery.img` на действительный путь к recovery.img
```cmd
fastboot boot путь\к\recovery.img
```

#### Запустите msc
> Если скрипт попросит запустить его снова, то выполните его ещё раз
```cmd
adb shell msc
```

### Назначьте WINNABU букву диска 
> [!NOTE]
> Вы можете пропустить этот шаг, если у WINNABU уже есть назначенная буква

> Запустите **DriveLetterAssigner** и нажмите **`Assign Drive Letter X to Windows Volume Only`**, чтобы автоматически назначить букву **X** для **WINNABU**

### Установка драйверов 
> [!Note]
> Обновление займёт от 3 до 6 часов, не волнуйтесь, это нормально. 

- Распакуйте архив с драйверами, затем откройте файл `OfflineUpdater.cmd` (если появляется ошибка, запустите вместо него `OfflineUpdaterFix.cmd`)

> Если он попросит вас ввести букву, введите букву диска **WINNABU** (которая должна быть **X**), затем нажмите enter

#### Перезагрузите ваше устройство
> [!Warning]
> Также убедитесь, что вы обновили образ UEFI в Android, иначе вы можете столкнуться с "blue/black screen of death" (BSoD) при загрузке в Windows.
```cmd
adb reboot
```
## Готово!