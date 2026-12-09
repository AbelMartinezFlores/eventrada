# Eventrada

Aplicación web de venta de entradas por tipo (General, VIP…) con aforo limitado.

## Qué hace

* **Visitantes:** Explorar el catálogo de eventos publicados y futuros, buscar por título o ciudad, y gestionar un carrito persistente en el navegador sin necesidad de iniciar sesión.
* **Compradores:** Crear cuenta, iniciar sesión, pagar con tarjeta (Stripe en modo de prueba), recibir sus entradas con código QR por email y consultar su historial.
* **Administradores:** Crear, editar, publicar y cancelar eventos (con subida de imagen y reembolsos automáticos), gestionar cuentas de usuario y consultar un panel de ventas con gráficos.

## Aspectos técnicos destacados

* **Control de concurrencia:** Reserva atómica de aforo en PostgreSQL mediante `UPDATE` condicional y restricción `CHECK`, validada con un test de 50 compras simultáneas sin sobreventa.
* **Pagos fiables:** Integración con Stripe Checkout y webhooks idempotentes como única fuente de verdad del pago.
* **Seguridad:** Autenticación con access token JWT en memoria, refresh token con rotación y detección de reutilización en cookie `httpOnly`, contraseñas con Argon2 y limitador de intentos de login.
* **Arquitectura limpia:** Monolito organizado por dominios en FastAPI (`events`, `users`, `orders`, `payments`, `admin`), errores en formato Problem Details (RFC 9457) y cliente del API generado automáticamente con `orval`.
* **Calidad y despliegue:** Tests unitarios, de integración con Testcontainers y de extremo a extremo (E2E) con Playwright, todo ejecutado en Docker.

## Stack tecnológico

* **Backend:** Python 3.14, FastAPI, SQLAlchemy 2 (asíncrono), Alembic, Pydantic 2, uv.
* **Base de datos y servicios:** PostgreSQL, Stripe (modo de prueba), Mailpit (entorno local).
* **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, Zustand, React Hook Form, Zod, orval.
* **Infraestructura y calidad:** Docker, Docker Compose, Nginx, Caddy, GitHub Actions, Ruff, mypy, pytest, Playwright.