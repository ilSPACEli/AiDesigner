# Діаграма розгортання — AiDesigner v2.1.0 (ЛР №10)

Як розміщено частини програми й дані та як вони зв'язані. Адреса сервера й БД — як в [інструкції запуску](../releases/v2.1.0.md#інструкція-запуску).

```mermaid
flowchart LR
    subgraph UserPC["«device» ПК / телефон користувача"]
        Browser["«execution environment»<br/>Браузер<br/>(сторінки Blazor, photoCanvas.js, Fabric.js)"]
    end

    subgraph AppHost["«device» Комп'ютер-сервер (Windows / Linux x64)"]
        subgraph Runtime["«execution environment» ASP.NET Core Runtime 8.0"]
            App["«artifact»<br/>AiDesigner-2.1.0<br/>(AiDesigner.dll, wwwroot, .env)<br/>Blazor Server + HTTP API /api/*<br/>:5245"]
        end
        Ollama["«execution environment»<br/>Ollama (необов'язково)<br/>:11434"]
    end

    subgraph Neon["«device» Neon (хмара)"]
        Pg[("«database»<br/>PostgreSQL<br/>CatalogItems, SavedResults, ResultAnalyses")]
    end

    Gemini["«external system»<br/>Google Gemini API<br/>(необов'язково)"]

    Browser -- "HTTP :5245<br/>сторінки + SignalR (WebSocket)" --> App
    App -- "HTTP :5245<br/>власні клієнти → /api/*" --> App
    App -- "TCP 5432, TLS<br/>Npgsql" --> Pg
    App -. "HTTPS, лише за згоди" .-> Gemini
    App -. "HTTP :11434" .-> Ollama
```

| Вузол | Що там | Звідки налаштування |
|---|---|---|
| ПК користувача | лише браузер; фото обробляється на сервері й не зберігається (NFR-04) | — |
| Комп'ютер-сервер | розпакований пакет `AiDesigner-2.1.0` + ASP.NET Core Runtime 8.0 | `.env` у каталозі пакета; `--urls http://localhost:5245` |
| Neon | PostgreSQL: каталог, збережені роботи й аналізи | `ConnectionStrings__Default` |
| Google Gemini | хмарний ШІ, режим «Хмарний ШІ» | `Ai__Gemini__ApiKey` (порожньо — вимкнено) |
| Ollama | локальний ШІ, режим «Локальний ШІ» | `Ai__Ollama__BaseUrl` |

Сторінки звертаються до власного HTTP API через `ApiBaseUrl` — тому стрілка від застосунку до самого себе: це той самий процес, але виклик іде через HTTP (як і в JMeter). Компоненти всередині застосунку — [components.md](components.md).
