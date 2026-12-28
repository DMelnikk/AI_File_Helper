# Study Assistant

Учебный ассистент: загружаешь PDF, задаёшь вопросы и получаешь ответы
со ссылкой на документ и страницу.

## Цель
Разобраться в Document Processing, embeddings, векторном поиске и RAG.

## Стек
- Laravel 13, Inertia, Vue 3 (TypeScript), Tailwind
- PostgreSQL 17 + pgvector (Docker, контейнер study-postgres)
- Laravel AI SDK + Ollama
- Embeddings: bge-m3 (1024 измерения)
- LLM: Qwen3 14B, сравнить с Gemma

## Как это работает
1. PDF -> текст по страницам
2. Текст -> куски (chunks)
3. Кусок -> вектор (embedding) -> PostgreSQL
4. Вопрос -> вектор -> 5 ближайших кусков
5. Вопрос + куски -> LLM -> ответ с источниками

## База данных

### documents
id, user_id, title, original_name, path, size, pages_count,
status (pending / processing / ready / failed), error, timestamps

### chunks
id, document_id, page_number, position, content, token_count,
language, embedding vector(1024), timestamps

## Решения
- Языки: русский, английский, румынский. Все куски в одной таблице.
- Кусок не выходит за пределы страницы, чтобы ссылка была точной.
- Румынские ş и ţ приводим к ș и ț.
- Чанкинг и промпт пишем сами, без готовых RAG-пакетов.
- Поиск только по документам текущего пользователя.
- Если ответа в документах нет, модель так и говорит.

## Этапы
- [x] 0. Проект, PostgreSQL, pgvector, Boost
- [ ] 1. Laravel AI SDK, таблицы documents и chunks
- [ ] 2. PDF -> текст -> куски (Artisan-команда)
- [ ] 3. Ollama, embeddings, поиск 5 ближайших кусков
- [ ] 4. Ответы LLM с источниками
- [ ] 5. Интерфейс: загрузка, список документов, чат
- [ ] 6. Очереди, статусы обработки, стриминг ответа
- [ ] 7. OCR, гибридный поиск, reranking
- [ ] 8. Тесты и карточки по материалам

## Проверка качества
15 вопросов с известной страницей, 5 из них на другом языке,
чем документ. Считаем, сколько раз нужная страница попала в топ-5.
