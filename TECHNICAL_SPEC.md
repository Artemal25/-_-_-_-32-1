# Техническое задание (актуализированное) — «МедПортал»

Документ приведён в соответствие с фактической реализацией веб-приложения «МедПортал».

## 1. Назначение системы
**«МедПортал»** — веб-приложение многопрофильной медицинской клиники для онлайн-записи пациентов к врачам, ведения расписания приёмов, фиксации врачебных заметок и администрирования клиники с разграничением доступа по ролям.

## 2. Технологический стек
- **Среда и язык**: Node.js 20+, TypeScript 5.9, pnpm-монорепозиторий.
- **Бэкенд**: Express 5, REST API (JSON), Zod-валидация (генерируется из OpenAPI 3.1 через Orval), `bcryptjs`, `jsonwebtoken`, `express-rate-limit`, `pino`.
- **База данных**: PostgreSQL + Drizzle ORM (`lib/db`).
- **Фронтенд**: React 19 + Vite + TypeScript + Wouter + TanStack Query + Tailwind CSS + Radix UI (`artifacts/medportal`).
- **Тестирование**: Vitest + Supertest (`artifacts/api-server/src/__tests__/api.test.ts`).

## 3. Роли пользователей и функциональные требования

### 3.1. Публичный доступ (Гость)
- Просмотр лендинга клиники (`/`) с переходом к записи и входу.
- Просмотр каталога активных врачей (`/doctors`) с фильтрацией по специальности (Терапевт, Кардиолог, Дерматолог, Педиатр).
- Просмотр карточки врача (`/doctors/:id`) и его свободных будущих слотов.
- Регистрация пациента (`/register`) и вход в систему (`/login`, включая блок «Тестовые аккаунты» для dev-проверки).

### 3.2. Пациент (`PATIENT`)
- Личный дашборд (`/patient`).
- Пошаговая запись на приём (`/patient/book`): выбор специальности → врача → свободного будущего слота → указание причины обращения.
- Просмотр своих записей (`/patient/appointments`), включая статусы и заметки врача.
- Отмена своей записи при соблюдении условий: запись не завершена (`status != COMPLETED`), не отменена и до начала приёма осталось строго больше 24 часов; при отмене будущий слот возвращается в статус `AVAILABLE`.
- Редактирование профиля (`/patient/profile`, `/profile`): ФИО и телефон.

### 3.3. Врач (`DOCTOR`)
- Личный дашборд (`/doctor`).
- Просмотр исключительно своих приёмов (`/doctor/appointments`).
- Смена статуса своего приёма (`CONFIRMED`, `COMPLETED`, `CANCELLED`; отмена завершённого приёма запрещена).
- Добавление и редактирование врачебной заметки (`doctorNote`).
- Управление собственным расписанием (`/doctor/schedule`): просмотр слотов, создание новых будущих непересекающихся слотов, блокировка/разблокировка доступного слота (забронированный слот заблокировать нельзя).
- Просмотр данных врача и редактирование ФИО/телефона (`/doctor/profile`).

### 3.4. Администратор (`ADMIN`)
- Дашборд со статистикой (`/admin`): число пациентов, врачей, пользователей, записей, разбивка записей по статусам, последние записи.
- Управление пользователями (`/admin/users`): список без `passwordHash`, создание, редактирование, блокировка и активация (`isActive`).
- Управление врачами (`/admin/doctors`): список всех врачей, создание врача (пользователь + профиль), редактирование специальности, лицензии, стажа, цены, описания и активности.
- Управление всеми записями клиники (`/admin/appointments`): просмотр, смена статуса, отмена (с освобождением будущего слота).
- Управление слотами клиники (`/admin/slots`): просмотр с фильтром по врачу, создание слота для любого врача.

## 4. Модель данных
- **User (`users`)**: `id`, `email` (unique), `passwordHash`, `fullName`, `phone`, `role` (`PATIENT | DOCTOR | ADMIN`), `isActive`, `createdAt`.
- **DoctorProfile (`doctor_profiles`)**: `id`, `userId` (unique FK → `users.id`), `specialty`, `licenseNumber`, `bio`, `experienceYears`, `consultationPrice`, `isActive`.
- **ScheduleSlot (`schedule_slots`)**: `id`, `doctorId` (FK → `doctor_profiles.id`), `startAt`, `endAt`, `status` (`AVAILABLE | BOOKED | BLOCKED`).
- **Appointment (`appointments`)**: `id`, `patientId` (FK → `users.id`), `doctorId` (FK → `doctor_profiles.id`), `slotId` (FK → `schedule_slots.id`), `status` (`PENDING | CONFIRMED | COMPLETED | CANCELLED`), `reason`, `doctorNote`, `createdAt`, `updatedAt`.

## 5. Требования к надёжности и безопасности
- Атомарное бронирование слота в SQL-транзакции (`UPDATE schedule_slots SET status = 'BOOKED' WHERE id = $slotId AND doctor_id = $doctorId AND status = 'AVAILABLE' AND start_at > NOW() RETURNING *`).
- Хэширование паролей через `bcryptjs`; исключение `passwordHash` из всех ответов API.
- JWT в `httpOnly` cookie (`sameSite=lax` на HTTP, `sameSite=none; secure` на HTTPS) + резервный заголовок `Authorization: Bearer` для работы во встроенных iframe-превью.
- Rate limit на `POST /api/auth/login`.
- Ограничение CORS в `production` разрешёнными доменами (`REPLIT_DOMAINS` / `CORS_ORIGIN`).
- Серверная валидация всех входных данных через Zod и единый формат ошибок `{ "error": string }`.
