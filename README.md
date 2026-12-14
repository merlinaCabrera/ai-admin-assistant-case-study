# AI Administrative Assistant for Tradespeople — Case Study

> **Asistente administrativa conversacional para prestadores de oficios independientes.**
> *Presupuestos, trabajos, cobros y facturación, resueltos hablando, con una IA que propone y una persona que confirma.*

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-async-005571?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

---

## 📌 Contexto

Producto en desarrollo dentro de una sociedad, hoy en etapa de **piloto**. El código y los datos son privados.
Este repositorio solo cuenta **qué problema resuelve y qué principios de diseño sigue**.

---

## 🔧 El problema

Electricistas, plomeros, gasistas y otros prestadores independientes trabajan solos o casi. La parte administrativa (presupuestar, registrar lo cobrado, emitir la factura, acordarse de qué se hizo en cada obra) les come horas que no cobran, y las herramientas existentes están pensadas para oficinas, no para alguien con el teléfono en la mano arriba de una escalera.

---

## 🧠 Principios de diseño

### La IA propone, la persona confirma
* El asistente **nunca guarda nada por su cuenta**. Cada cambio que sugiere queda como una propuesta pendiente, y el prestador la confirma con un botón.
* Para acciones con efecto fiscal, la confirmación humana es obligatoria siempre.

### Herramientas tipadas, nunca SQL
* El modelo solo puede usar herramientas con parámetros validados. No escribe consultas, no elige el cliente sobre el que opera y no calcula montos: eso lo hace el backend.

### Lo que escriben otros es dato, no instrucción
* Notas, documentos y textos de terceros le llegan al modelo marcados con su origen, y el asistente no tiene herramientas que salgan a internet.

### Aislamiento entre clientes en la base de datos
* Multi-tenant con **Row-Level Security** de PostgreSQL: cada tabla de negocio tiene su política y la aplicación se conecta con un rol que no puede saltearla.
* Si falta el contexto de tenant, la consulta falla antes de tocar la base, y la base igual devuelve cero filas (fail-closed).
* Un test de catálogo impide crear una tabla sin su política, y cada tabla suma tests de aislamiento entre tenants.

### Historial que no se reescribe
* Nada se edita en el lugar: una corrección anula y crea de nuevo, y un presupuesto enviado queda congelado.

---

## 🛠️ Stack

| Capa | Tecnología |
| :--- | :--- |
| **Frontend** | React 18 + TypeScript + Vite + Tailwind CSS (PWA) |
| **Backend** | Python 3.11 + FastAPI async + SQLAlchemy 2 + Alembic |
| **Base de datos** | PostgreSQL con Row-Level Security |
| **Trabajos en segundo plano** | Cola sobre PostgreSQL, con tareas idempotentes |
| **IA** | Modelos de lenguaje con herramientas tipadas |
| **Infraestructura** | Contenedores Docker, CDN en el edge y protección anti-bot |

---

## ✅ Calidad

* **Más de 2.000 tests de backend**, incluidos tests de aislamiento entre tenants y tests que vigilan reglas de arquitectura.
* Auditorías de seguridad periódicas antes de cada etapa.

---

## 👤 Autora

**Merlina Cabrera**
Ingeniera en Computación (UNLP) · Full Stack Developer

* 💼 LinkedIn: [linkedin.com/in/merlina-cabrera](https://www.linkedin.com/in/merlina-cabrera)
* 🐙 GitHub: [@merlinaCabrera](https://github.com/merlinaCabrera)
