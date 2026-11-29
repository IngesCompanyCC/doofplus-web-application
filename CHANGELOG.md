# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/) y el proyecto sigue [Semantic Versioning](https://semver.org/lang/es/).

## [Unreleased]

## [3.0.1] - 2026-11-29
### Fixed
- README: la sección Demo access vuelve a listar las cuentas de prueba de cada entorno (QA/QC, Producción y Administración), con su contraseña y su código de dos pasos.

## [3.0.0] - 2026-11-29
### Added
- Manufacturing: el jefe de producción rechaza una orden planificada con su motivo (US57), desde la lista o el detalle de la orden; el detalle muestra el motivo de una orden rechazada.

### Changed
- **Breaking:** la Web App llama a las rutas en plural y sin verbos de la DoofPlus Platform 2.0.0 (por ejemplo, `POST /production-batches/{id}/executions` en vez de `/start`), por lo que necesita esa versión del API.
- Organizations: se quitan las llamadas a los endpoints de actividades y facturas, que el API no ofrece.

### Removed
- La Fake API con json-server (`server/`, los scripts `server` y `server:prod` y la dependencia): la Web Application usa solo la DoofPlus Platform.

## [1.2.0] - 2026-11-15
### Changed
- Toda la Web App usa el API de la DoofPlus Platform (`VITE_PLATFORM_API_URL`); se quita la fake API.
- IAM: inicio de sesión con la plataforma, verificación en dos pasos, perfiles de rol desde `/roles` e invitaciones desde `/invitations`.
- Organizations e IoT Monitoring, Subscriptions (planes, suscripción, pagos y cambio de plan), Manufacturing (productos, fórmulas, órdenes, lotes y materias primas) y Quality & Compliance leen y guardan en la plataforma.

### Added
- Contact us muestra los estados de envío y de error.

### Fixed
- Contact us ofrece los entornos por rol en vez de una demostración.

## [1.1.0] - 2026-11-14
### Added
- Estructura del repositorio: README, CONTRIBUTING, CHANGELOG, LICENSE y ADRs.
- Búsqueda de un registro por su código desde la barra superior.
