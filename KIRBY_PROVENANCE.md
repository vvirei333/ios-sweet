# Kirby Q1.1 — контрольная точка сборки XNU

Этот файл добавлен проектом Kirby (Y700 / XNU research) и **не меняет** ни патчи, ни workflow.
Назначение: до запуска сборки зафиксировать, чтó именно собирается.

## База

| Параметр | Значение |
|---|---|
| Репозиторий | `dipa-studio/ios-sweet` |
| Коммит | `45263bee51df4a0f55cdf9c649af886399488ddb` (2026-10-23, «update website») |
| Сборщик | `blacktop/darwin-xnu-build` @ `663906528d1cd5ea8fde7de6f16de73db9511549` |
| XNU | `8796` (`MACOS_VERSION=13.5`) |
| Конфигурация | `MACHINE_CONFIG=SWEET`, `KERNEL_CONFIG=DEVELOPMENT` |
| Патчи | `xnu/patches/*` — 85 файлов, SHA256 в `KIRBY_PATCHES.sha256` |
| Сводный хэш списка | см. `KIRBY_PATCHES.sha256` (SHA256 самого файла фиксируется в журнале) |

## Ограничения (решение владельца)

1. Патчи `0001–0081` не изменяются.
2. QEMU-патчи (`0082+` у asoft-ios) не добавляются.
3. Зависимости не обновляются автоматически.
4. XNU 8796 не подменяется на 11215.
5. Если `macos-14` недоступен — сборка останавливается, runner не меняется молча.

## Окружение (как в upstream workflow)

| Компонент | Значение |
|---|---|
| Runner | `macos-14` (Xcode 15.x: iig совместим с ABI IORPC XNU 8796) |
| Xcode | выбирается как `/Applications/Xcode_*.app` с наименьшей версией (`sort -V | head -1`) |
| Homebrew | `jq gum bash cmake ninja` |
| Заглушка | `/usr/local/bin/xcodes` → `exit 0` |
| actions | `actions/checkout@v4`, `actions/upload-artifact@v4` |
| Таймаут | 120 минут |

## Ожидаемые артефакты

- `xnu-kernel`: `kernel.*` + `SHA256SUMS`.
- `xnu-buildtree`: дерево сборки (`buildtree.tgz`) для локальных компиляций.

## Как воспроизвести

```
gh workflow run xnu.yml -R <owner>/ios-sweet --ref kirby-q1.1 \
  -f macos_version=13.5 -f kernel_config=DEVELOPMENT -f machine_config=SWEET
```

Артефакты скачиваются `gh run download <run-id> -n xnu-kernel`.

## Разрешённое изменение Q1.1 (2026-12-02)

Решение владельца: `macos-14` выведен, разрешён `macos-15` + патч `0167`.

| Элемент | Значение |
|---|---|
| Runner | `macos-15` (изменён только `runs-on`) |
| Исходный workflow | сохранён байт-в-байт: `kirby/archive/xnu.github-workflow.ios-sweet-45263be.yml`, SHA256 `f25fdb24d19d65a9ad1b9d3848b77f6edbf80d695b5b72581ea8594ab634546b` |
| Патч | `xnu/patches/0167-apollo-iorpc-kernelcontent-xcode16.patch` |
| Источник патча | `aTechGeekDev/ios-apollo` @ `1f75f381e31da96de537653fbac2252d2eb80418`, файл `xnu/patches/0167-...` |
| SHA256 патча | `a9cfa2791a381b5392a41dcd842a9b91d32625d14d7bc7fe4c503ddd2a597b6d` (байт-в-байт копия) |
| Что меняет | `iokit/IOKit/IORPC.h`: поле `IORPCMessage *kernelContent` под `#ifdef KERNEL`; `iokit/Kernel/IOUserServer.cpp`: `rpc.kernelContent = NULL` |
| Зачем | `iig` Xcode 16 генерирует код, читающий это поле; без него сборка на `macos-15` не сходится с ABI XNU 8796 |

**Граница:** это совместимость старого XNU с новым генератором `iig`, а не часть порта на Qualcomm.
В ветку 11215 не переносится: там Xcode 16 штатный (см. `docs/REFERENCE_LANDSCAPE.md`).

Проверка на чистом дереве: `xnu-8796.141.3`, staged-скрипты, затем `81/81` патчей серии и `0167` —
`git apply --check` = 0. Локально staged-скрипты `0019`/`0026` доходят до копирования исходников и падают
на `xcrun` (его нет на Windows); в CI `xcrun` есть, поэтому там они проходят целиком.