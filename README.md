# 🚀 Sistema de Microservicios Financieros (Ecuador)

Este repositorio contiene la solución técnica para el sistema de gestión de **Clientes** y **Cuentas Bancarias**, implementada con una arquitectura orientada a eventos y microservicios de alto rendimiento.

---

## 🏗️ Arquitectura y Tecnologías
* **Java 21** & **Spring Boot 3.4+**
* **Arquitectura Hexagonal:** Separación clara entre Dominio, Aplicación e Infraestructura.
* **Spring WebFlux:** Programación reactiva no bloqueante.
* **Spring Data R2DBC:** Persistencia reactiva con PostgreSQL.
* **Apache Kafka:** Comunicación asíncrona entre microservicios (Event-Driven).
* **Testcontainers:** Pruebas de integración reales con contenedores Docker.
* **Docker & Docker Compose:** Orquestación completa del ecosistema.

---

## 📂 Repositorios del Proyecto

Puedes acceder al código fuente detallado de cada microservicio en los siguientes enlaces:

* 🔗 [**Customer Service Repository**](https://github.com/RonnyChamba/customer-service) - Gestión de clientes y lógica de notificaciones.
* 🔗 [**Account Service Repository**](https://github.com/RonnyChamba/account-service) - Gestión de cuentas y procesamiento de movimientos financieros.

---

## 🛠️ Guía de Inicio Rápido

### 1. Requisitos Previos
* **Docker** y **Docker Compose** instalados.
* **Java 21** instalado (para ejecución local).
* **Maven 3.9+**.
