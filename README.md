# Динар — AI Engineer | Multi-Agent LLM, On-Device ML & Business Automation

[![Портфолио](https://img.shields.io/badge/Портфолио-master20o.github.io-10B981?style=for-the-badge)](https://master20o.github.io/)
[![Telegram](https://img.shields.io/badge/Telegram-@soixa__offi-38BDF8?style=for-the-badge)](https://t.me/soixa_offi)

Проектирую и внедряю прикладных ИИ-агентов, мультимодальные ML-пайплайны и системы автоматизации бизнес-процессов — от быстрых MVP и Telegram-ботов до сквозной аналитики, веб-приложений и серверной инфраструктуры.

- **Сайт-портфолио (подробные кейсы и архитектура):** [https://master20o.github.io/](https://master20o.github.io/)
- **Telegram:** [@soixa_offi](https://t.me/soixa_offi)
- **Телефон:** `+7 (977) 695-97-25`

---

## Ключевые реализованные системы

- **Мультиагентный AI-конвейер «Бот-сценарист» (Reels / Shorts)**  
  Telegram (`Telethon`, `SQLite`) → мультимодальный видеоразбор (`Gemini`: хуки `0–3` сек, таймкоды, речь, триггеры удержания) → сценарист (`Claude Opus`, адаптация под базу товаров) → контроль качества (`Claude Sonnet`, `JSON Schema`, `Chrome DevTools MCP`).

- **Локальный ML-комплекс автоматического видеомонтажа (Apple Silicon)**  
  Запуск одной командой напрямую с папки или SSD: пословная транскрибация (`GigaAM` / `Whisper` + `Silero VAD`), автовырезка пауз и неудачных дублей, синхронизация камеры и микрофона, шумоподавление (`DeepFilterNet`, `-16 LUFS`), кадрирование лица (`CoreML` / `YuNet`) и рендер (`FFmpeg VideoToolbox`) для горизонтальных выпусков и вертикальных роликов.

- **Сквозная аналитика и Telegram-система управления «контент-заводом» (e-com на WB / Ozon)**  
  `Python ETL` + `PostgreSQL` + `n8n` + `React`-дашборд на **26 000+ публикаций** из соцсетей и воронки продаж маркетплейсов + Telegram-бот кураторов и креаторов (контроль норм, автопредупреждения, страйки, апелляции с пересчётом плана, отгулы и каникулы).

- **Интерактивный веб-проектировщик освещения и розеток**  
  Живое демо: [https://master20o.github.io/remont-lighting-plan/](https://master20o.github.io/remont-lighting-plan/) (`JavaScript`, `HTML5 / CSS3 / SVG`, `GitHub Pages`).

- **Дополнительно:** прототип ERP/юнит-экономики для товарного бизнеса с Китаем (аналог «МойСклад»), аналитический советник торговых сигналов (`Python 3.12`, `Pydantic`, `Pandas`, `NumPy`, `PyArrow`), отказоустойчивый личный VPN в США со Split Tunneling (`Docker`, `Xray VLESS + XTLS-Reality`, `sing-box`).

---

## Основной стек

- **AI & ML:** `AI Agents`, `Multi-Agent Orchestration`, `Gemini`, `Claude Opus / Sonnet`, `OpenAI API`, `Prompt Engineering`, `Chrome DevTools MCP`, `Whisper`, `GigaAM`, `Silero VAD`, `DeepFilterNet`, `CoreML / OpenCV`
- **Backend & Automation:** `Python 3.12`, `Telegram Bot API`, `Telethon`, `n8n`, `Playwright`, `FFmpeg`, `Pandas / NumPy`, `Pydantic`, `HTTPX`, `Pytest`
- **Data, Web & Infra:** `PostgreSQL`, `SQLite`, `JavaScript`, `React`, `HTML5 / CSS3 / SVG`, `Docker`, `Linux VPS`, `Cloudflare Workers`, `Git / GitHub Pages`, `Xray / sing-box`
