# Дизайн SPEC-001: Проектная основа

## Объём изменения

Только документация и правила исключения локальных файлов из Git.

## Структура документов

- docs/product/PROJECT_CHARTER.md — видение и границы продукта.
- docs/development/AI_PDLC.md — процесс разработки с AI.
- docs/development/SDD_GUIDE.md — требования к спецификациям.
- docs/development/AGENT_RULES.md — ограничения для AI-агентов.
- docs/development/SPEC_TEMPLATE.md — шаблон будущих спецификаций.
- docs/architecture/overview.md — логическая архитектура.
- docs/architecture/decisions/ — зафиксированные архитектурные решения.
- docs/design/ui-guidelines.md — визуальные принципы.
- specs/001-project-foundation/ — текущая спецификация этапа.

## Решения и границы

На этом этапе не создаём исходный код, Gradle wrapper, конфигурацию JavaFX или SQL-схему. Не устанавливаем PostgreSQL и не выбираем конкретные версии сторонних библиотек.

Документы описывают целевое направление, а детали реализации должны уточняться в следующих спецификациях.
