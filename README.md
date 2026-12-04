# Zapret Control

Нормальный GUI для **zapret 2.0** на Windows: **YouTube, Discord, Steam, Dota 2** без терминала и без Python. Внутри **winws2 + Lua** и пресеты Flowseal 2.0.0. Готовый EXE — скачай и запусти.

**English:** Windows GUI for zapret (DPI censorship bypass) — YouTube, Discord, Steam, Dota 2. Ready-to-run EXE, no Python required.

![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-0078D4)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB)
![Build](https://img.shields.io/badge/build-PyInstaller-2B2B2B)

![Zapret Control](screenshot.png)

## Скачать

**Готовая сборка (Python не нужен):**

[Zapret-Control-Windows.zip](https://github.com/Evinthelost/zapret-gui-/releases/latest/download/Zapret-Control-Windows.zip)

Зеркало в репозитории: [release/Zapret-Control-Windows.zip](release/Zapret-Control-Windows.zip)

Либо: `Code` → `Download ZIP`, внутри архива открой `release/Zapret-Control-Windows.zip`.

## Быстрый старт

1. Распакуй папку `ZapretControl` в путь без русских букв, например `C:\ZapretControl`.
2. Запусти `ZapretControl.exe` и подтверди UAC.
3. По умолчанию запускается пресет **EXP** — он стабильно пробивает YouTube. Если не работает, нажми **АВТОПОДБОР**.
4. Нажми **ПРОВЕРКА** — все 8 пунктов должны быть `OK`.

Python, pip и зависимости для запуска **не нужны**. Всё собрано в EXE.

## Что умеет

- **24 пресета Flowseal 2.0**: Стандарт, ALT, ALT2–ALT14, EXP, FTA, SIMPLE. Переключаются вручную в статус-карточке; по умолчанию **EXP**.
- **АВТОПОДБОР** — сначала проверяет текущий пресет без перезапуска. Если всё ок — сразу заканчивает. Иначе перебирает лучшие пресеты и останавливается на первом идеальном.
- **DNS-ПОДБОР** — проверяет Quad9, Cloudflare, Google и Yandex и ставит тот, с которым резолвятся YouTube, Steam и Discord. VK/Mail.ru, SafeDNS и AdGuard в список больше не входят.
- **ПРОВЕРКА** — DNS, YouTube, YouTube CDN, Steam Store, Steam Community, Steam Help, Discord, Discord CDN.
- Профили: Универсальный, YouTube, Discord, Steam + Dota, Максимум.
- Тумблеры: DNS-фикс, Teredo/IPv6, игровой UDP, автозапуск, стоп при выходе.
- Steam (store/community/CDN) и LoliLand исключены из DPI-обхода — после фикса DNS/Teredo они работают напрямую.
- Автоматически останавливает старую службу `zapret`, чтобы не было конфликта.
- Тёмный интерфейс, лог, диагностика, открытие списков.

## DNS

При первом запуске и по кнопке **DNS-ПОДБОР** проверяются:

| DNS | Адреса |
|---|---|
| Quad9 | `9.9.9.9`, `149.112.112.112` |
| Cloudflare | `1.1.1.1`, `1.0.0.1` |
| Google | `8.8.8.8`, `8.8.4.4` |
| Yandex | `77.88.8.8`, `77.88.8.1` |

Выбирается первый, который отдаёт нормальные адреса YouTube/Steam/Discord и проходит проверку связи. Исходный DNS сохраняется в `utils/gui-dns-backup.json`; тумблер **DNS-фикс** возвращает всё как было.

DNS можно выбрать вручную в селекторе статус-карточки: **Авто / Quad9 / Cloudflare / Google / Yandex / Свой / Системный (сброс)**. Пункт **Свой** открывает окно, где можно ввести любые IPv4-адреса основного и резервного DNS.

## Dota

По умолчанию игровой UDP не трогается, чтобы не портить пинг. Если Dota лагает:

1. Выключи Radmin VPN и другие VPN.
2. Выбери профиль **Steam + Dota**.
3. Если не помогло — включи **Игровой UDP (пинг!)** и перезапусти движок.

## Сборка из исходников

```bat
python -m pip install -r requirements-build.txt
python -m PyInstaller --noconfirm --clean --onedir --windowed ^
  --name ZapretControl --icon build_assets\zapret.ico ^
  --distpath build_dist --workpath build_work --specpath build_spec ^
  zapret_gui.py
```

Затем положи рядом с `ZapretControl.exe` папки `bin`, `lua`, `lists`, все `general*.bat` и `service.bat` из релизного архива. Без `lua` и пресетов winws2 не запустится.

## Важно

- EXE без цифровой подписи. SmartScreen может предупредить: **Подробнее → Выполнить в любом случае**.
- Нужны права администратора: WinDivert работает на уровне драйвера.
- Программа меняет системный DNS и отключает Teredo/ISATAP/6to4. Оба действия обратимы тумблерами.
- `general*.bat` и `service.bat` входят в сборку, но GUI сам запускает выбранный пресет. Не запускай .bat вручную вместе с GUI — будет два движка.
- Автозапуск создаёт задачу планировщика `ZapretControlPy`.

## Компоненты и лицензии

См. [NOTICE.md](NOTICE.md). В сборку входят `winws2.exe`, Lua-скрипты и списки из zapret 2.0 / Flowseal 2.0.0, а также WinDivert. У них свои лицензии; GUI-код — MIT.



## Ключевые слова

zapret, запрет, zapret 2.0, zapret gui, Zapret Control, обход блокировок, обход DPI, DPI bypass, winws2, Lua, YouTube, Discord, Steam, Dota 2, Windows, WinDivert, скачать zapret, zapret для Windows, zapret discord youtube.
