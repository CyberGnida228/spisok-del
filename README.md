# spisok-del
Что внутри проекта

server/
index.js — REST API для задач и проектов
package.json — зависимости и скрипт start
db.js — утилиты чтения/записи данных
data.json — базовый JSON-хранилище
client/
package.json — зависимости и скрипт start
tsconfig.json — конфигурация TypeScript
public/index.html — базовая страница

src/
index.tsx — входная точка
App.tsx — основная логика приложения
api.ts — API-клиент
types.ts — общие типы
styles.css — базовые стили
components/
TaskForm.tsx
TaskCard.tsx
TaskList.tsx
ProjectPanel.tsx
start-dev.sh — запуск сервера и клиента одновременно (Linux/macOS)
start-dev.bat — аналогичный скрипт для Windows
Быстрый старт
Адрес API: http://localhost:5000
Клиент: http://localhost:3000
Установить зависимости и запустить сервер

cd server
npm install
npm start
В отдельном окне терминала запустить клиент
cd client
npm install
npm start
Открыть в браузере: http://localhost:3000
Архитектура и данные

Клиентская часть: SPA на React + TypeScript

Серверная часть: Express API

Хранение данных: локальный JSON (data.json) на сервере
Модели:

Task
id: string
title: string
due: string (ISO datetime)
description: string
tags: string[]
priority: 'low' | 'medium' | 'high' | 'urgent'
projectId?: string
completed: boolean
createdAt: string
updatedAt: string
Project
id: string
name: string
description?: string
createdAt: string
updatedAt: string
API: основные эндпойнты
Projects

GET /projects — список проектов
POST /projects — создать проект { name, description? }
GET /projects/:id — получить проект
PUT /projects/:id — обновить проект
DELETE /projects/:id — удалить проект
Tasks

GET /tasks — получить список дел
POST /tasks — создать дело { title, due, description, tags, priority, projectId? }
GET /tasks/:id — получить дело
PUT /tasks/:id — обновить дело
DELETE /tasks/:id — удалить дело
POST /tasks/:id/add-to-project — привязать к проекту { projectId }
GET /tasks/search?title=&description=&tag=&priority=&projectId= — поиск по названию, описанию, тегу, приоритету, проекту
GET /tasks/by-range?range=day|week|month — формирование списка на день/неделю/месяц

Как устроен проект (структура файлов)
server/
index.js
db.js
data.json
package.json
client/
package.json
tsconfig.json
public/
index.html
src/
index.tsx
App.tsx
api.ts
types.ts
styles.css
components/
TaskForm.tsx
TaskCard.tsx
TaskList.tsx
ProjectPanel.tsx
start-dev.sh
start-dev.bat
Пример использования curl (для тестирования API)
Получить все задачи:

curl -s http://localhost:5000/tasks

Создать задачу:
curl -X POST http://localhost:5000/tasks
-H "Content-Type: application/json"
-d '{"title":"Сделать отчет","due":"2026-07-20T12:00:00Z","description":"Подготовить отчёт по проекту","tags":["work","report"],"priority":"high"}'
Создать проект:

curl -X POST http://localhost:5000/projects
-H "Content-Type: application/json"
-d '{"name":"Проект А","description":"Описание проекта"}'
Привязать задачу к проекту:

curl -X POST http://localhost:5000/tasks/task_123/add-to-project
-H "Content-Type: application/json"
-d '{"projectId":"proj_456"}'
