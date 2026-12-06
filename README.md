# Valtraza · ValleTech

Aplicación web para gestionar servicios de mantenimiento y reparación de computadores: recepción del equipo, asignación del técnico, diagnósticos, actividades, repuestos, supervisión y seguimiento del cliente.

El cliente consulta con un código de seguimiento y no necesita cuenta. Administrador y técnico ingresan con cuentas activadas y permisos propios.

## Cómo explorar el proyecto

- [Abrir la demo web](https://valtraza-validacion.vercel.app/) y recorrer la consulta de servicios por código.
- [Consultar la guía por rol](docs/uso/README.md) para ver cómo trabajan administración y técnicos desde la recepción del equipo hasta el cierre.
- [Revisar la versión 1.2.0](https://github.com/meneses1111/Valtraza/releases/tag/v1.2.0) para ver las reglas de cierre y la evidencia de pruebas de esa entrega.

## Documentación

La [ERS definitiva 1.1 y los documentos de diseño](documentacion/README.md) están disponibles en el repositorio para contrastarlos con la implementación.

**[GitBook de Valtraza](https://meneses1111.github.io/Valtraza/)** — documentación pública con índice y búsqueda.

- [Inicio de la documentación](docs/README.md) y [índice completo](docs/SUMMARY.md).
- [Instalación y operación](docs/instalacion/README.md).
- [Guía de uso por rol](docs/uso/README.md).
- [Solución de problemas](docs/instalacion/solucion-de-problemas.md).
- [Estado y evidencias de pruebas](docs/pruebas/estado-y-evidencias.md).

GitHub Pages aloja el GitBook tras el primer despliegue de `main`. El workflow **Revisar GitBook** comprueba las páginas, la navegación y los recursos antes de desplegar desde `main`; después verifica por HTTPS las páginas públicas y sus recursos. Las ejecuciones también conservan una vista previa descargable.

## Arquitectura

El sistema se organiza en seis módulos: Clientes y equipos, Técnicos, Cuentas y acceso, Servicios, Mantenimientos y reparaciones, y Consulta y seguimiento.

```mermaid
flowchart TB
    CE["Clientes y equipos RF04 RF05"]
    TE["Técnicos RF02"]
    CA["Cuentas y acceso RF01 RF03"]
    SE["Servicios RF06 RF07"]
    MR["Mantenimientos y reparaciones RF08 a RF12"]
    CS["Consulta y seguimiento RF13 RF14"]
    CA --> TE
    SE --> CE
    SE --> TE
    MR --> SE
    CS --> SE
    CS --> MR
```

La flecha representa consumo de una interfaz, del módulo consumidor al proveedor; no representa el orden de atención ni una clave foránea.

### Correspondencia entre requisitos y código

Esta tabla identifica los seis módulos del diseño. Los controladores de cuentas y de técnicos tienen responsabilidades diferentes. El cliente no inicia sesión.

| Módulo del diseño | Requisitos | Controladores | Servicios y modelos principales |
| --- | --- | --- | --- |
| Clientes y equipos | RF04, RF05 | `ClientesEquipos/ClientesController`, `ClientesEquipos/EquiposController`, `Servicios/FichaClienteController` | `RegistroClientesEquipos`; `Cliente`, `Equipo`. La ficha utiliza `HistorialEquipos` para leer servicios anteriores. |
| Técnicos | RF02 | `Tecnicos/TecnicosController` | `RegistroTecnicos`; `Tecnico`. Registra personas; no crea cuentas. |
| Cuentas y acceso | RF01, RF03 | `AccesoController`, `CuentasController` | `Acceso`; `Usuario`. El administrador crea cuentas de técnicos; ambos roles activan e ingresan por el mismo acceso. |
| Servicios | RF06, RF07 | `Servicios/ServiciosController` | `GestionServicios`, `HistorialEquipos`; `Servicio`. Registra, genera códigos, asigna y reasigna; conserva estado y avances. |
| Mantenimientos y reparaciones | RF08–RF12 | `TrabajoTecnico/MisServiciosController`, `DiagnosticosController`, `TrabajosController`, `RepuestosController`, `EstadosController` | `RegistroTrabajoTecnico`, `LecturaAvance`, estados `Pendiente`, `EnCurso`, `Completado`; modelos distintos `Diagnostico`, `Trabajo`, `Repuesto`. Completar exige diagnóstico y una actividad de mantenimiento o reparación. |
| Consulta y seguimiento | RF13, RF14 | `Supervision/SupervisionController`, `Consulta/ConsultaController` | `SupervisionServicios`, `ConsultaPublica`; consulta `GestionServicios` y `LecturaAvance`. El cliente solo obtiene un resumen permitido por código. |

Las dependencias entre servicios de módulos van del consumidor al proveedor: Cuentas y acceso → Técnicos; Servicios → Clientes y equipos y Técnicos; Mantenimientos y reparaciones → Servicios; Consulta y seguimiento → Servicios y Mantenimientos y reparaciones. El computador de la consulta pública se obtiene a través de Servicios. El controlador de supervisión compone además el filtro de técnicos. La regla de diagnóstico pertenece a Mantenimientos y reparaciones; Servicios no depende de ese módulo.

Las ocho entidades de negocio son `Usuario`, `Tecnico`, `Cliente`, `Equipo`, `Servicio`, `Diagnostico`, `Trabajo` y `Repuesto`, en una sola base PostgreSQL. `Trabajo.tipo` distingue mantenimiento de reparación; no existen dos tablas de actividades. El cliente del servicio se obtiene por `Servicio → Equipo → Cliente`. `sessions` es infraestructura de Laravel, no una novena entidad de negocio. Las capas son Presentación, Control, Lógica de negocio, Acceso a datos y Datos; un módulo puede tener varios controladores.

`CuentasController` usa `Acceso` para crear cuentas de técnicos. `RegistroTecnicos` registra a las personas y Servicios consulta ese registro para asignarlas. `FichaClienteController` usa `HistorialEquipos` para la ficha administrativa. El técnico modifica sus servicios asignados y puede leer las actividades completadas del mismo equipo. Diagnósticos, trabajos y repuestos se guardan en modelos Eloquent distintos.

Consulta el [diagrama revisado y la comparación con GitDiagram](docs/arquitectura/analisis-gitdiagram.md).

## Concordancia y recursos públicos

- [Concordancia entre ERS, diseño, código y entregas](docs/cierre/concordancia.md).
- [Recursos públicos del proyecto](docs/cierre/README.md).

## Entorno de la aplicación

Laravel 12, PHP 8.3, PostgreSQL 18, Blade y Bootstrap 5.3. El entorno de pruebas de referencia usa Nginx con HTTPS (Herd en Windows). Los recursos de interfaz están incluidos en `public/assets`; no hace falta compilar JavaScript para iniciar la aplicación.

Cada integrante configura su propio `.env`. Las pruebas automáticas requieren una base exclusiva porque recrean tablas y tipos ENUM. Seguir la [guía de instalación](docs/instalacion/README.md) antes de ejecutar migraciones o pruebas.

## Estado y contribuciones

`develop` reúne el avance del equipo y la versión estable se integra a `main` mediante un PR. Luis mantiene la matriz y las evidencias de los ciclos de pruebas en `pruebas`.

El alcance corresponde a la ERS definitiva 1.1, de RF01 a RF14 y de RNF01 a RNF09. El [estado de pruebas](docs/pruebas/estado-y-evidencias.md) reúne los tres ciclos. En el repositorio anterior, el [PR #47](https://github.com/meneses1111/Valtraza-Valletech/pull/47) contiene el plan, el informe y la evidencia del ciclo 3.
