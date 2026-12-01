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