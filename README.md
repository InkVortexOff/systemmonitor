# SmartMonitor

[![Paper](https://img.shields.io/badge/Paper-1.21-2f6fb3?style=flat-square)](https://papermc.io/)
![Minecraft](https://img.shields.io/badge/Minecraft-1.21-3fa34d?style=flat-square)
![Java](https://img.shields.io/badge/Java-17-orange?style=flat-square)
![Version](https://img.shields.io/badge/version-2.0.0-blue?style=flat-square)

Smart server monitoring with profiler, graphs and diagnostics

[Скачать последний релиз](https://github.com/InkVortexOff/systemmonitor/releases/latest) · [Все релизы](https://github.com/InkVortexOff/systemmonitor/releases) · [Сообщить о проблеме](https://github.com/InkVortexOff/systemmonitor/issues)

## Возможности

- **Smart server monitoring with profiler, graphs and diagnostics**
- Команда `/monitor` — SmartMonitor main command
- Гибкая конфигурация (`config.yml`): разделы `flush-interval-seconds`, `gui-refresh-ticks`, `retention-days`, `hud`, `allowed-commands`, `rules`.

## Команды

| Команда | Описание |
| --- | --- |
| `/monitor` | SmartMonitor main command · `/monitor <gui|profiler|graphs|actions|reload>` |

## Права

| Право | Назначение |
| --- | --- |
| `smartmonitor.admin` | Full access |
| `smartmonitor.developer` | Profiler and developer tools |
| `smartmonitor.moderator` | View metrics and actions history |
| `smartmonitor.graphs.sign` | Place graph signs |
| `smartmonitor.graphs.map` | Use graph maps |

## Установка

1. Скачайте `SmartMonitor-2.0.0.jar` со страницы релизов.
2. Положите jar в папку `plugins/` сервера Paper.
3. Запустите сервер — конфигурация появится в `plugins/SmartMonitor/config.yml`.

## Сборка из исходников

```bash
mvn clean package
```

## Автор

Разработано студией **InkVortexOff**.

## Лицензия

MIT — см. файл [LICENSE](LICENSE).
