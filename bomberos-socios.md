# BomberosSocios
## Gestión de socios, cuotas y cobradores

**[Ver código](https://github.com/serviojoaquin/BomberosSocios)** · **[Portfolio de Joaquín Servio](https://joaquinservio.com)**

| | |
| --- | --- |
| Desarrollo | Trabajo conjunto de Joaquín Servio y Javier Gardella |
| Tipo de sistema | Aplicación web de gestión para una asociación de bomberos |
| Stack | C#, .NET 10, ASP.NET Core, Angular 21, TypeScript, EF Core y SQL Server |
| Arquitectura | Capas de dominio, aplicación, infraestructura y web |
| Funcionalidades | Socios, categorías, cobradores, cuotas, permisos y reportes PDF |

## Contexto y alcance

BomberosSocios organiza la administración de socios y sus cuotas: categoría, cobrador asignado, afiliación, estado y reportes. Es un desarrollo conjunto de Joaquín Servio y Javier Gardella.

El proyecto parte de **BaseApp**, basada en [Clean Architecture de Jason Taylor](https://github.com/jasontaylordev/CleanArchitecture), versión de plantilla 10.8.0. La documentación del repositorio describe la migración de una aplicación anterior, SociosApp2. Por eso se distingue la base reutilizada de las funcionalidades del dominio Bomberos: no se presenta la plantilla, sus ejemplos ni sus pruebas como trabajo original del sistema.

## Funcionalidades implementadas en el repositorio

| Área | Comportamiento visible en el código |
| --- | --- |
| Socios | Alta y edición, categoría, cobrador, afiliación, datos de contacto y estado activo/pasivo |
| Categorías y cobradores | Administración de categorías e importes, cobradores y vínculo con usuarios |
| Cuotas | Generación por año y por socio o cobrador; registro de cobro, bonificación y cambio a impaga |
| Acceso | Identidad con cookies, roles, permisos por operación y restricciones de socios/cuotas por cobrador |
| Reportes | Generación de PDF de cuotas por socio y año, impresión y descarga agrupada |
| Consultas | Cuotas cobradas/impagas por cobrador y estadísticas de cobranza |
| Integraciones | Código para cajas, órdenes y suscripciones con Mercado Pago; requiere configuración externa |

## Arquitectura

```mermaid
flowchart LR
  A["Angular y TypeScript"] --> B["ASP.NET Core: endpoints"]
  B --> C["Application: commands y queries"]
  C --> D["Domain: socios y cuotas"]
  C --> E["Interfaces de infraestructura"]
  E --> F["EF Core y SQL Server"]
  E --> G["Reportes PDF"]
  E --> H["Servicios de Mercado Pago"]
```

La interfaz consume un cliente TypeScript generado desde OpenAPI con NSwag. Los endpoints envían comandos y consultas mediante MediatR. Las reglas y entidades del dominio se separan de la persistencia, los reportes y los servicios externos.

| Carpeta | Responsabilidad |
| --- | --- |
| [src/Domain](https://github.com/serviojoaquin/BomberosSocios/tree/master/src/Domain) | Entidades, estados, eventos y permisos |
| [src/Application](https://github.com/serviojoaquin/BomberosSocios/tree/master/src/Application) | Casos de uso, validación, DTO e interfaces |
| [src/Infrastructure](https://github.com/serviojoaquin/BomberosSocios/tree/master/src/Infrastructure) | Persistencia, migraciones, Identity, PDF e integraciones |
| [src/Web](https://github.com/serviojoaquin/BomberosSocios/tree/master/src/Web) | API, documentación OpenAPI/Scalar y frontend Angular |
| [src/AppHost](https://github.com/serviojoaquin/BomberosSocios/tree/master/src/AppHost) | Orquestación local con .NET Aspire |
| [tests](https://github.com/serviojoaquin/BomberosSocios/tree/master/tests) | Proyectos de pruebas por capa |

## Decisiones técnicas que se pueden revisar

**Reglas del dominio.** La entidad [Cuota](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Domain/Entities/Cuota.cs) concentra cambios de estado y fechas de cobro/bonificación. La configuración de EF Core declara un índice único por socio, año y mes.

**Operaciones separadas.** [GenerarCuotas](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Application/Cuotas/Commands/GenerarCuotas/GenerarCuotas.cs) selecciona socios activos, considera la fecha de afiliación, calcula importes según la categoría y genera reportes. [CobrarCuotas](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Application/Cuotas/Commands/CobrarCuotas/CobrarCuotas.cs) registra el cobro con un proveedor de tiempo inyectado.

**Autorización en el servidor.** Los [endpoints de Socios](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Web/Endpoints/Socios.cs) exigen permisos; los comandos y consultas también declaran autorización. [CobradorActual](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Application/Common/Services/CobradorActual.cs) resuelve el cobrador asociado al usuario. [CuotaRules](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Application/Cuotas/CuotaRules.cs) verifica la existencia y pertenencia de las cuotas solicitadas.

**Interfaz de gestión.** [SociosComponent](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Web/ClientApp/src/app/socios/socios.component.ts) usa formularios reactivos, validadores, signals, una tabla compartida y mensajes de error. La visibilidad de acciones en la interfaz complementa las comprobaciones del backend.

**Documentos del lado del servidor.** [ReportService](https://github.com/serviojoaquin/BomberosSocios/blob/master/src/Infrastructure/Reports/ReportService.cs) compone los PDF con QuestPDF. La infraestructura también incluye combinación de documentos con PDFsharp.

**Persistencia evolutiva.** El repositorio conserva migraciones incrementales de EF Core para categorías, cobradores, socios, cuotas y reportes. La configuración de acceso y las migraciones forman parte del sistema, no de un almacenamiento temporal del navegador.

## Un recorrido para revisar el código

Para seguir el alta de un socio de extremo a extremo:

1. `src/Web/ClientApp/src/app/socios/socios.component.ts`: formulario y llamada al cliente de API.
2. `src/Web/Endpoints/Socios.cs`: endpoint, permiso y envío del comando.
3. `src/Application/Socios/Commands/CreateSocio/CreateSocio.cs`: validación y handler.
4. `src/Domain/Entities/Socio.cs`: modelo de dominio.
5. `src/Infrastructure/Data/`: contexto, configuraciones y migraciones.

Este recorrido permite evaluar la conexión entre interfaz, contrato HTTP, reglas de aplicación y persistencia.

## Preparar el entorno local

Requisitos del repositorio:

- SDK .NET compatible con `global.json`, que fija 10.0.201 con `rollForward: latestFeature`.
- Node.js y npm compatibles con Angular 21.
- Docker para ejecutar el recurso SQL configurado por AppHost, o una configuración de desarrollo de SQL Server preparada por separado.
- Configuración de desarrollo propia; las integraciones externas requieren sus credenciales de prueba.

Con el entorno preparado:

```bash
git clone https://github.com/serviojoaquin/BomberosSocios.git
cd BomberosSocios
dotnet restore BaseApp.slnx
dotnet build BaseApp.slnx
cd src/Web/ClientApp
npm ci
cd ../../..
dotnet run --project src/AppHost
```

El dashboard de Aspire muestra los endpoints del backend y frontend. La API expone OpenAPI y una referencia con Scalar. El arranque inicializa la base configurada y aplica migraciones, por lo que corresponde usar una base de desarrollo.

Para cambios de contrato, el proyecto genera el cliente con `npm run generate-api` dentro de ClientApp a partir del OpenAPI producido por el backend.

## Pruebas y estado de validación

El repositorio incluye proyectos de pruebas unitarias, funcionales, de integración y aceptación. Para ejecutar los unitarios:

```bash
dotnet test tests/Domain.UnitTests
dotnet test tests/Application.UnitTests
```

Las suites funcionales y de aceptación requieren preparar sus servicios y navegadores. Parte de los tests existentes corresponde a ejemplos heredados de la plantilla, como TodoItems, TodoLists y Colour: su presencia no demuestra cobertura de las reglas de socios y cuotas.

Esta documentación se contrastó con el código público. No se incluye un resultado de compilación, una ejecución del sistema, un porcentaje de cobertura ni una validación de pagos realizada durante esta revisión.

## Alcance y siguientes mejoras

- Agregar pruebas específicas de cuotas, fechas de afiliación, cobros y restricciones por cobrador.
- Comprobar los flujos de integración en un entorno de prueba configurado para Mercado Pago.
- Preparar una demo con datos ficticios y capturas de las pantallas de gestión.
- Automatizar compilación y pruebas para que el resultado de cada cambio sea visible.
- Mantener explícitos los aportes del desarrollo conjunto y la procedencia de la plantilla y del sistema anterior.

La documentación menciona antecedentes de uso del sistema anterior y una migración. Aquí se presenta el código disponible; no se atribuye a esta versión un despliegue público o una migración de datos completada que no se haya verificado.

## Qué aporta al portfolio

Un proyecto de gestión con un dominio concreto, frontend y backend separados, persistencia relacional, autorización, documentos e integraciones externas. Complementa los trabajos de presentación comercial de HSF y Bellevue y permite conversar sobre arquitectura, reglas de negocio y colaboración.

**Desarrollo conjunto: Joaquín Servio y Javier Gardella.**  
**Base técnica: BaseApp y Clean Architecture de Jason Taylor.**

