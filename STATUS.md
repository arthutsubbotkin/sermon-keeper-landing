# STATUS — sermon-keeper-landing

Обновлено: 2026-12-02

## Сейчас
Лендинг + блог Sermon Keeper на sermonkeeper.app. Astro SSG, деплой на Vercel. 12 статей в блоге, SEO настроен.

## Последнее сделано
- 02.12 НЕ выложено (ждёт превью и «ок» Артура): возврат трафика блога после падения позиций в ноябре.
  - Главная: в H1 над «Never lose a sermon again» добавлена строка «The sermon notes app for iPhone» (класс .h-kicker); в блоке «Why Sermon Keeper?» — «is a sermon notes app». Причина: после редизайна 02.11 в H1 пропал ключ, главная упала с ~6 на ~9 позицию, «sermon notes app» — с 7.7 на 12.
  - best-ai-sermon-transcription-app: metaTitle «Best Sermon Transcription Apps in 2027 (6 AI Tools)», «in 2026» → «in 2027», два новых FAQ (best sermon transcription app; как перевести проповедь в текст на iPhone), дата 2 декабря. Причина: при тех же показах CTR упал 2.8% → 0.9%.
  - best-sermon-notes-apps, best-bible-notes-apps, best-free-sermon-notes-apps: «in 2026» → «in 2027» в заголовках/карточках/схеме; «We tested … in 2026» → «updated for 2027». Даты обновления не трогали.
  - Ссылки «sermon notes app» на главную из bible-reading-plan-2027 и soap-bible-study-method.
  - Сборка проверена в чистой копии (astro build OK). node_modules в репо — под macOS, в Linux не собираются.
- 02.11 в проде: новая главная (герой, how it works, Obadiah, FAQ 14 вопросов, синий финальный баннер FinalBanner), шапка-островок на всех страницах (на страницах без героя всегда закреплена), баннер в блоге по сетке статей, новая нижняя стикер-панель, копирование почты в подвале, события ui_click и faq_toggle в GA4.
- 28.10 в проде (коммит 27fda6a): GA4 на G-G5X7TV8P56 (старый G-M8FJDVHNCY убран), события scroll_depth и article; обновлены 5 статей (sermon notes + PDF-шаблон, SOAP, best AI transcription, Bible references, Bible versions); на главной ссылка на статью о заметках. Редизайн главной не выложен: патч в Marketing/site-drafts/.
- Миграция с чистого HTML на Astro
- 12 статей в блоге (sermon recording, church notes, AI transcription, SOAP method и др.)
- SEO: Google Search Console, Analytics (G-G5X7TV8P56 с 28.10), sitemap, JSON-LD
- CTA-система: inline + final card + sticky bar, чёткие лимиты

## Решения
- Astro SSG + Vercel
- Домен sermonkeeper.app
- build.format: 'directory', trailingSlash: 'never' — сохранение URL старого сайта
- Два формата CTA: ArticleCTA (inline) и ArticleCTACard (final)

## Ждёт Артура
- Search Console: запросить индексирование 5 обновлённых статей.
- GA4: проверить события в реальном времени; зарегистрировать параметры ct, article, page_path, depth.
- Решить судьбу редизайна главной (патч от 09.10).
- Уточнить: статус индексации блога в GSC
- Уточнить: планируются ли новые статьи?

## Дальше
- Неизвестно, уточнить у Артура
