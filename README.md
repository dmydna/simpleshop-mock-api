# Simple Shop - Mock API 🧪

[![MSW](https://img.shields.io/badge/MSW-FF6A33?style=for-the-badge&logo=mockserviceworker&logoColor=white)](https://mswjs.io/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![REST](https://img.shields.io/badge/Architecture-RESTful%20Adapted-0A66C2?style=for-the-badge)](#arquitectura-y-alcances)

Mock API basada en **MSW (Mock Service Worker)** desarrollada para el e-commerce **Simple Shop**. Permite desarrollar, probar y desplegar demos del frontend sin depender del backend en Spring Boot/MySQL, replicando casi la totalidad de sus endpoints bajo una adaptación RESTful en memoria.

---

## 🛠️ Tecnologías Principales

- **Intercepción de Red:** Mock Service Worker (MSW)
- **Motor de Datos:** Base de datos en memoria escrita en JavaScript
- **Configuración Relacional:** JSON estático de relaciones unilaterales
- **Contrato HTTP:** Adaptación RESTful alineada con la API real

---

## ✨ Funcionalidades Principales

- **Cobertura Amplia de Endpoints:** Reproducción de casi todos los endpoints de la API real (productos, usuarios, listados, autenticación y flujos asociados).
- **Base de Datos en Memoria (JS):** Estado mutable durante la sesión para simular operaciones CRUD sin persistencia externa.
- **Relaciones Unilaterales por JSON:** Definición declarativa y estática de vínculos entre entidades para resolver referencias sin un motor relacional completo.
- **Simulación de Roles y Sesiones:** Respuestas coherentes con perfiles de usuario/administrador y estados de autenticación esperados por el cliente.
- **Assets Estáticos de Prueba:** Soporte para imágenes de productos y recursos de usuarios sincronizados junto con el mock.
- **Aislamiento para Build/Demo:** Pensada para inyectarse de forma controlada en entornos de prueba o demos (por ejemplo, vía scripts de sincronización en `prebuild`).

---

## 🏛️ Arquitectura y Alcances

La arquitectura sigue un enfoque **RESTful adaptado** al entorno del navegador/worker:

- **Sin motor SQL ni transacciones ACID:** Las consultas, filtros y paginación se resuelven en memoria.
- **Relaciones unilaterales:** El JSON estático modela dependencias en un sentido para evitar ciclos complejos y mantener predecible la hidratación de respuestas.
- **Alcance realista:** Se prioriza fidelidad de contratos, códigos de estado y formas de payload por sobre garantías de seguridad reales (JWT/cookies firmadas en servidor o cifrado criptográfico real son simulados).

---

## 📁 Estructura del Proyecto

```text
simpleshop-mock-api/
├── public/               # Imágenes de productos, usuarios y archivos estáticos de prueba
├── src/
│   ├── mocks/            # Handlers MSW, base en memoria, seeders y utilidades
│   ├── config/           # JSON estático de configuración de relaciones unilaterales
│   └── main.jsx          # Entry point de integración con MSW para el proyecto host
└── README.md
