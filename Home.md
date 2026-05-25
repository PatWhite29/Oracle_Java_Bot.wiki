# Kairo — Documentación

Kairo es un sistema de gestión de tareas y proyectos diseñado para equipos de desarrollo. Permite planificar sprints, asignar y seguir tareas, ver métricas de rendimiento del equipo, y gestionar todo desde el portal web o directamente desde Telegram mediante **Kairo Bot**.

---

## Componentes principales

| Componente | Descripción |
|---|---|
| **Portal Web** | Interfaz React para gestión completa de proyectos, sprints y tareas |
| **Kairo Bot** | Bot de Telegram integrado — consulta y actualiza tareas con comandos o lenguaje natural |
| **API REST** | API sobre `/api/v1` para integraciones externas o uso directo |

---

## Por dónde empezar

### Soy nuevo en Kairo
→ Lee la guía [Empezando](Empezando) para registrarte, crear tu primer proyecto y vincular Telegram.

### Quiero entender cómo funciona
→ Revisa [Conceptos Clave](Conceptos-Clave) para entender proyectos, sprints, tareas y permisos.

### Quiero usar el bot de Telegram
→ Ve directamente a [Bot de Telegram — Kairo Bot](Bot-de-Telegram).

### Soy manager y quiero gestionar el equipo
→ Lee [Permisos y Roles](Permisos-y-Roles) y [Gestión de Sprints](Gestion-de-Sprints).

### Quiero integrar con la API
→ Consulta la [Referencia de API](Referencia-de-API).

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Java 21 + Spring Boot 3 |
| Base de datos | Oracle Autonomous DB |
| Frontend | React + Tailwind CSS |
| Autenticación | JWT (sesiones de 24 horas) |
| Infraestructura | Oracle Cloud Infrastructure (OCI) |
| Bot Telegram | Kairo Bot — integrado en el monolito |
| NLU | Claude API (lenguaje natural en Telegram) |
