# UML-диаграммы системы «МедПортал»

Все диаграммы актуальны и отражают фактическую реализацию проекта. Формат — Mermaid (отображается в GitHub, GitLab, VS Code и большинстве Markdown-просмотрщиков).

---

## 1. Диаграмма вариантов использования (Use Case Diagram)

```mermaid
flowchart LR
    Guest([Гость])
    Patient([Пациент])
    Doctor([Врач])
    Admin([Администратор])

    subgraph Public["Публичные функции"]
        UC1(Просмотр лендинга)
        UC2(Просмотр каталога врачей и фильтр)
        UC3(Просмотр карточки врача и слотов)
        UC4(Регистрация пациента)
        UC5(Вход в систему)
    end

    subgraph PatientArea["Кабинет пациента"]
        UC6(Запись на свободный слот)
        UC7(Просмотр своих записей и заметок)
        UC8(Отмена своей записи > 24 ч)
        UC9(Редактирование ФИО и телефона)
    end

    subgraph DoctorArea["Кабинет врача"]
        UC10(Просмотр своих приёмов)
        UC11(Подтверждение / завершение / отмена)
        UC12(Добавление заметки к приёму)
        UC13(Создание и блокировка слотов)
    end

    subgraph AdminArea["Панель администратора"]
        UC14(Просмотр статистики клиники)
        UC15(Управление пользователями)
        UC16(Управление врачами)
        UC17(Управление всеми записями)
        UC18(Создание слотов для врачей)
    end

    Guest --> UC1 & UC2 & UC3 & UC4 & UC5
    Patient --> UC2 & UC3 & UC6 & UC7 & UC8 & UC9
    Doctor --> UC10 & UC11 & UC12 & UC13 & UC9
    Admin --> UC14 & UC15 & UC16 & UC17 & UC18 & UC9
```

---

## 2. Диаграмма классов и модели данных (Class / ER Diagram)

```mermaid
classDiagram
    class User {
        +int id
        +string email
        +string passwordHash
        +string fullName
        +string? phone
        +UserRole role
        +boolean isActive
        +timestamp createdAt
    }

    class DoctorProfile {
        +int id
        +int userId
        +string specialty
        +string licenseNumber
        +string? bio
        +int experienceYears
        +int consultationPrice
        +boolean isActive
    }

    class ScheduleSlot {
        +int id
        +int doctorId
        +timestamp startAt
        +timestamp endAt
        +SlotStatus status
    }

    class Appointment {
        +int id
        +int patientId
        +int doctorId
        +int slotId
        +AppointmentStatus status
        +string reason
        +string? doctorNote
        +timestamp createdAt
        +timestamp updatedAt
    }

    User "1" -- "0..1" DoctorProfile : имеет профиль врача
    DoctorProfile "1" -- "0..*" ScheduleSlot : расписание врача
    User "1" -- "0..*" Appointment : пациент записывается
    DoctorProfile "1" -- "0..*" Appointment : врач принимает
    ScheduleSlot "1" -- "0..*" Appointment : слот приёма
```

---

## 3. Диаграмма последовательности: атомарное бронирование слота (Sequence Diagram)

```mermaid
sequenceDiagram
    actor Patient as Пациент (UI)
    participant API as Express API (/api/appointments)
    participant Auth as requireAuth + requireRole(PATIENT)
    participant DB as PostgreSQL (Транзакция)

    Patient->>API: POST /api/appointments { doctorId, slotId, reason }
    API->>Auth: Проверка JWT (cookie / Bearer) и роли PATIENT
    alt Не авторизован или неверная роль
        Auth-->>Patient: 401 / 403 { error }
    else Доступ разрешён
        API->>DB: BEGIN TRANSACTION
        API->>DB: UPDATE schedule_slots SET status='BOOKED'<br/>WHERE id=slotId AND doctor_id=doctorId<br/>AND status='AVAILABLE' AND start_at > NOW() RETURNING *
        alt 0 строк обновлено (слот занят / заблокирован / в прошлом)
            DB-->>API: []
            API->>DB: ROLLBACK
            API-->>Patient: 400 / 404 / 409 { error }
        else Слот успешно зарезервирован
            DB-->>API: bookedSlot
            API->>DB: INSERT INTO appointments (status='PENDING', ...)
            API->>DB: COMMIT
            API-->>Patient: 201 AppointmentItem
        end
    end
```

---

## 4. Диаграмма состояний: жизненный цикл записи и слота (State Diagram)

### 4.1. Состояния записи (`Appointment.status`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Пациент создал запись
    PENDING --> CONFIRMED : Врач / Админ подтвердил
    PENDING --> CANCELLED : Пациент (>24 ч) / Врач / Админ отменил
    CONFIRMED --> COMPLETED : Врач / Админ завершил приём
    CONFIRMED --> CANCELLED : Пациент (>24 ч) / Врач / Админ отменил
    COMPLETED --> [*]
    CANCELLED --> [*]
```

### 4.2. Состояния слота расписания (`ScheduleSlot.status`)

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE : Врач / Админ создал слот
    AVAILABLE --> BOOKED : Пациент забронировал (транзакция)
    BOOKED --> AVAILABLE : Запись отменена (если startAt > NOW)
    AVAILABLE --> BLOCKED : Врач заблокировал слот
    BLOCKED --> AVAILABLE : Врач разблокировал слот
```

---

## 5. Диаграмма компонентов (Component Diagram)

```mermaid
flowchart TB
    subgraph Client["artifacts/medportal (React + Vite + Tailwind)"]
        Pages["Страницы (19 маршрутов, Wouter)"]
        Guard["Role Guard & Auth Context"]
        Hooks["@workspace/api-client-react<br/>(TanStack Query + customFetch)"]
    end

    subgraph Spec["lib/api-spec"]
        OpenAPI["openapi.yaml (Orval codegen)"]
    end

    subgraph Server["artifacts/api-server (Express 5)"]
        MW["CORS + cookieParser + rateLimit + JWT Auth"]
        Routes["Маршруты: auth / public / patient / doctor / admin"]
        Zod["@workspace/api-zod (Валидация)"]
    end

    subgraph Data["lib/db"]
        Drizzle["Drizzle ORM Schema"]
        PG[(PostgreSQL)]
    end

    OpenAPI -.генерирует.-> Hooks
    OpenAPI -.генерирует.-> Zod
    Pages --> Guard --> Hooks
    Hooks -- "HTTP JSON (cookie + Bearer)" --> MW
    MW --> Routes
    Routes --> Zod
    Routes --> Drizzle --> PG
```
