# Sistema EMSI

Sistema web de gestión hecho para Corporación EMSI, pensado para que sus trabajadores registren clientes, proveedores, extintores, ventas y servicios de recarga y mantenimiento.

**Estado:** hay partes sin terminar (ver [Limitaciones conocidas](#limitaciones-conocidas)); el historial de commits es de agosto de 2025.

<p>
  <img alt="C#" src="https://img.shields.io/badge/C%23-9c2f26?style=flat-square">
  <img alt=".NET 8" src="https://img.shields.io/badge/.NET_8-9c2f26?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="ASP.NET Core MVC" src="https://img.shields.io/badge/ASP.NET_Core_MVC-9c2f26?style=flat-square">
  <img alt="Entity Framework Core 9" src="https://img.shields.io/badge/EF_Core_9-9c2f26?style=flat-square">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-9c2f26?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Bootstrap 5" src="https://img.shields.io/badge/Bootstrap_5-9c2f26?style=flat-square&logo=bootstrap&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-9c2f26?style=flat-square&logo=docker&logoColor=white">
</p>

[Qué hace](#qué-hace) · [Tecnologías](#tecnologías) · [Cómo ejecutarlo](#cómo-ejecutarlo) · [English summary](#english-summary)

## Qué hace

Pantallas y funciones que implementa el código. Sobre el guardado de fechas, ver [Limitaciones conocidas](#limitaciones-conocidas).

- **Acceso.** Inicio y cierre de sesión con usuario y contraseña (cookies; la contraseña se guarda como hash) y una página con los datos del perfil.
- **Empleados.** Lista, alta con usuario y rol, edición y eliminación.
- **Clientes y proveedores.** Alta, edición y eliminación, con validación del número de documento y aviso de datos repetidos.
- **Recepción de extintores.** Formularios para la recepción por fecha y proveedor y para la carga de varios extintores a la vez. El código suma la cantidad cuando ya hay uno operativo con el mismo agente, clase y capacidad.
- **Inventario.** Tabla de extintores y reporte en PDF, para ver en el navegador o descargar.
- **Ventas.** Formulario de registro (fecha, método de pago, total, cliente, empleado y extintor) y listado.
- **Servicio técnico.** Se elige cliente, trabajador y tipo de servicio, y se agregan extintores ya vendidos:
  - mantenimiento, con 14 puntos de revisión y un porcentaje de validez;
  - recarga, con material, kilogramos y presión final.

  Cada tipo de servicio tiene además su listado de registros.
- **Exportación a Excel** de las líneas del servicio que se está registrando.
- **Calendario.** Vista mensual de eventos, con pantallas para crearlos, editarlos y eliminarlos.

## Tecnologías

| Parte | Tecnología |
|---|---|
| Aplicación | C# y ASP.NET Core MVC sobre .NET 8, con vistas Razor |
| Datos | Entity Framework Core 9.0.6 con Npgsql 9.0.0 sobre PostgreSQL |
| PDF | QuestPDF 2025.5.1 (licencia Community) |
| Excel | EPPlus 8.0.5 (configurado para uso no comercial) |
| Interfaz | Bootstrap 5, jQuery 3.6.0, FullCalendar 5.11.0 y flatpickr |
| Despliegue | Dockerfile y `railway.json` |

## Estructura

```text
EMSI_Corporation.sln        solución
Dockerfile                  compilación y ejecución en contenedor
railway.json                configuración para Railway
EMSI_Corporation/
  Program.cs                configuración, conexión a la base y datos iniciales
  appsettings.json          cadena de conexión
  Controllers/              acceso, recepción, inventario, ventas, servicios y calendario
  Data/AppDBContext.cs      modelo de datos (19 entidades)
  Migrations/               migraciones para PostgreSQL
  Models/  ViewModels/      clases de datos y de formularios
  Views/                    pantallas Razor y el generador del PDF de inventario
  wwwroot/                  estilos, scripts, imágenes y librerías
```

## Cómo ejecutarlo

Se necesita el SDK de .NET 8, un servidor PostgreSQL y conexión a internet (para los paquetes NuGet y para las librerías que la interfaz carga desde CDN).

**1. Contraseña del administrador.** Al arrancar con una base sin usuarios, el programa crea el usuario `admin`. Antes del primer arranque, cambia el marcador `TU_CONTRASENA` de `EMSI_Corporation/Program.cs` por una contraseña propia.

**2. Cadena de conexión.** La que trae `appsettings.json` no sirve tal cual: apunta al nombre de red interno que usa Railway y lleva el marcador `TU_CONTRASENA` en lugar de la contraseña. Se puede editar ese archivo o definir una variable de entorno, que tiene prioridad sobre él.

PowerShell:

```powershell
$env:ConnectionStrings__CadenaSQL = "Host=localhost;Port=5432;Database=emsi;Username=postgres;Password=TU_CONTRASENA"
```

bash:

```bash
export ConnectionStrings__CadenaSQL="Host=localhost;Port=5432;Database=emsi;Username=postgres;Password=TU_CONTRASENA"
```

Si existe la variable `DATABASE_URL` (formato `postgresql://USUARIO:CLAVE@HOST:PUERTO/BASE`), el programa la usa en lugar de la anterior y exige una conexión con SSL.

**3. Arrancar.**

```bash
cd EMSI_Corporation
dotnet run
```

Se abre en <http://localhost:5043>. Entra con `admin` y la contraseña del paso 1. En modo de desarrollo, que es el de este comando, la base y sus tablas se crean solas si no existen.

**Con Docker.** El contenedor arranca en modo de producción y aplica las migraciones; usa para él una base distinta de la de desarrollo. Desde la raíz del repositorio:

```bash
docker build -t sistema-emsi .
docker run --rm -p 8080:8080 -e ConnectionStrings__CadenaSQL="Host=HOST;Port=5432;Database=emsi_docker;Username=postgres;Password=TU_CONTRASENA" sistema-emsi
```

La aplicación queda en <http://localhost:8080>. Si PostgreSQL corre en la misma computadora, con Docker Desktop el `HOST` es `host.docker.internal`.

**Datos de ejemplo.** La cabecera del PDF de inventario (`Views/Inventario/InventarioPDF.cs`) lleva una dirección, teléfonos y un correo ficticios. La imagen de la pantalla de acceso (`wwwroot/Imagenes/EMSI_logo.png`) es un recuadro genérico, que se puede reemplazar por otra con el mismo nombre.

## Pruebas

El repositorio no incluye proyecto de pruebas ni pruebas automatizadas.

## Limitaciones conocidas

- No tiene pruebas automatizadas y el control de acceso por roles quedó sin terminar.
- Las fechas se envían a la base sin convertir a UTC y las columnas son `timestamp with time zone`: con PostgreSQL, guardar recepciones, ventas, mantenimientos y eventos del calendario falla hasta que se corrija. Consta por lectura del código; no se probó en ejecución.
- En los servicios, la firma del cliente y las imágenes de evidencia no se guardan, y las líneas sin confirmar quedan en la memoria del servidor.
- El modelo tiene tablas (menús, comprobantes de venta, visitas e informes técnicos) que aún no tienen pantallas.

## Autoría

Los commits de este repositorio son de Fabricio Obando ([@Federjj](https://github.com/Federjj)).

---

## English summary

- Web management system built for Corporación EMSI, intended for its staff to record clients, suppliers, fire extinguishers, sales, and refill and maintenance services. Some parts are unfinished; the commit history is from August 2025.
- The code implements screens for employees, clients and suppliers, extinguisher reception, inventory with a PDF report, sales and a monthly calendar.
- Technical service screens: a 14-point maintenance checklist with a validity percentage, refill records and Excel export of the service being entered.
- ASP.NET Core MVC on .NET 8, C#, Entity Framework Core 9 with PostgreSQL, QuestPDF, EPPlus and Bootstrap. Includes a Dockerfile and a Railway configuration.
- To run it you need the .NET 8 SDK and PostgreSQL: set your own admin password and connection string in place of the placeholders, then `dotnet run` inside `EMSI_Corporation`.
- Dates are sent to the database without conversion to UTC and the columns are `timestamp with time zone`: with PostgreSQL, saving receptions, sales, maintenance records and calendar events fails until this is fixed. This comes from reading the code; it was not tested by running it.
- Other known gaps: no automated tests, and role-based access control is unfinished.
- Commits in this repository are by Fabricio Obando ([@Federjj](https://github.com/Federjj)).
