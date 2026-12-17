# Sistema de Gestión de Transporte

Aplicación web para una agencia de transporte de pasajeros: el administrador carga y asigna viajes a choferes, y cada chofer ve sus viajes del día con el mapa del origen y destino.

Trabajo práctico cuatrimestral de **Programación III** (Tecnicatura Universitaria en Programación, UTN FRGP), hecho en equipo entre octubre y diciembre de 2023.

> Este repositorio es un fork del [repositorio original del equipo](https://github.com/matinicotra/TP-SistemaGestion-AgenciaTransporte).

## Funcionalidades

**Administrador**
- Panel de viajes del día, con búsqueda por fecha (calendario) y filtro por chofer o por viaje.
- Alta, modificación y baja de **viajes** (origen y hasta 3 destinos, importe, medio de pago, estado y pago).
- ABM de **choferes**, **clientes** y **vehículos**, con detalle de cada uno y su historial de viajes.

**Chofer**
- Lista de sus viajes asignados, con el mapa del origen o destino (Google Maps Embed).
- Botón para contactar al cliente por WhatsApp y marcar el viaje como pagado.

**General**
- Login con dos roles (administrador y chofer) y control de acceso por sesión en cada página.

## Arquitectura

Solución en 3 capas (.NET Framework 4.8):

| Proyecto | Responsabilidad |
|---|---|
| `Dominio` | Clases del modelo: `Viaje`, `Chofer`, `Cliente`, `Vehiculo`, `Domicilio`, `Zona`, `Usuario`… |
| `Negocio` | Acceso a datos con ADO.NET (`SqlConnection`) y lógica de negocio por entidad |
| `TPCuatrimestal` | Web Forms (ASP.NET) con master page y Bootstrap |

**Base de datos (SQL Server):** tablas de personas, choferes, clientes, vehículos, zonas, domicilios, viajes y usuarios, con integridad referencial. Incluye stored procedures para el resumen de viajes, los viajes por día y la baja lógica de clientes.

## Cómo correrlo

Requiere Windows, Visual Studio y SQL Server Express.

1. Ejecutar `DDBB/DDBB_Equipo13.sql` (crea la base `BBDD_Equipo13`) y después `DDBB/Datos_DDBB_Equipo13.sql` (datos de prueba ficticios).
2. Abrir `TPCuatrimestal-Equipo13.sln` en Visual Studio. La conexión apunta a `.\SQLEXPRESS` con autenticación de Windows (`Negocio/AccesoDatos.cs`).
3. Para ver los mapas, poner una clave propia de Google Maps Embed API en `Web.config` → `appSettings` → `GoogleMapsEmbedKey`.
4. Ejecutar (F5) e ingresar con `admin@admin.com` / `123` (administrador) o `chofer@chofer.com` / `123` (chofer).

## Limitaciones conocidas

Es un trabajo académico, no un sistema productivo: las contraseñas se guardan en texto plano y la cadena de conexión está en el código. En un proyecto real usaría hash de contraseñas (por ejemplo, bcrypt) y configuración externa por entorno.

## Equipo

- Brian Sablich — [@briansablich](https://github.com/briansablich)
- Matías Nicotra — [@matinicotra](https://github.com/matinicotra)
- Julián Centurión — [@Julycen97](https://github.com/Julycen97)

## Stack

C# · ASP.NET Web Forms · .NET Framework 4.8 · ADO.NET · SQL Server · Bootstrap
