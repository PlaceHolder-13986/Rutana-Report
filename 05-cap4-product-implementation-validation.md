<div style="page-break-before: always;"></div>

# Capítulo IV: Product Implementation & Validation

# 4. Product Implementation & Validation

## 4.1. Software Configuration Management

### 4.1.1 Software Development Environment Configuration
|Actividad|Herramientas/Guía|Propósito| Tipo de acceso /Ruta |
|---------|-----------------|----------|--------------------|
|Gestión de proyecto|Trello|Organizar y dar seguimiento a las tareas asignadas|[Trello][1]|
|Gestión de requerimientos|Gherkin Conventions|Definir criterios de aceptación y validación para los user stories|[Guía Gherkin][2]|
|Producto UI/UX|Figma|Diseño de interfaces (wireframes y mockups) y prototipos|[Figma][3]|
|Landing Page|Visual Studio Code|Edición y desarrollo del código de las pantallas|[VS Code][4]|
|Control de versiones|Git|Gestión de versiones del código de la Landing Page, FrontEnd y BackEnd|[Git][5]|
|Event Storming|Miro|Colaboración y modelado de los procesos involucrados en los Bounded Context|[Miro][7]|
|Diagramas|PlantUML|Generación de diagramas UML requeridos de la aplicación|[PlantUML][8]|
    
### 4.1.2. Source Code Management

Para el manejo del codigo fuente de Rutana se organiza en repositorios independientes que facilita la gestión, revisión y el despliegue de los diferentes artefactos del proyecto.

|     Artefacto     |     URL del Repositorio  |   
|:---: |:---: | 
| Proyect Report  | [Report][9] |
| Landing Page  | [LandingPage][10] |
| FrontEnd Web Application  | [FrontEnd][11] |
| BackEnd Web Services  | [Backend][12] |

***GitFlow WorFlow***

Se implemento GitFlow cómo flujo de trabajo para organizar el desarrollo de los artefactos por funcionalidades, mantener una separación del codigo para evitar errores y mantener ramas de desarrollos especificas para cada módulo o bounded context

***Ramas principales***

1.  main: Rama pincipal para versiones estables y desplegables de los artefactos
2.  develop: Rama de integración utilizada para consolidar las funcionalidades o cambios previos a la versión final del producto

***Ramas de soporte***

1.  feature/*:  Rama creada a partir del develop para poder implementar nuevas funcionalidades.

Convención: `feature/<nombre-corto-descriptivo>`
Ejemplo: `feature/chapter 1`

2.  docs/*: Ramas creadas para los cambios relacionados a la documentación del proyecto.

Convención: ` docs/<parte-del-documento>`  
Ejemplo: `docs/presentation`

3.  fix/*: Ramas utilizadas para corregir errores criticos en los artefactos.

Convención:  `hotfix/<descripción-corta>`
Ejemplo: `hotfix/fix-item-validation`

***Semantic Versioning***

Se aplica Semantic Versioning 2.0.0, con el formato:

- **MAJOR**: Cambios incompatibles con las versiones anteriores del artefacto.
- **MINOR**: Nuevas funcionalidades compatibles con versiones anteriores del artefacto.
- **PATCH**: Correcciones menores y ajustes sin afectar funcionalidades del artefacto.

Ejemplo de versión: `v1.3.2`

***Conventional Commits***

La organización utilizó la especificación de los Conventional Commits para mantener un orden y claridad en los mensajes de cada commit realizado por los integrantes. En este caso la estructura general de cada commit seria la siguiente: ` tipo(enfoque opcional): <descripción> `

Ejemplos de los commits utilizados

-  **chore: setup initial folder structure and empty markdown files**
-  **docs(chap-5): added headers for Chapter 5**
-  **fix(chap 1-2): fix merging problems for Chapter 1 and 2**


### 4.1.3. Source Code Style Guide & Conventions

En esta sección se describen las convenciones de estilo y nomenclatura adoptadas para los lenguajes, frameworks y librerías utilizados en la aplicación móvil de BevTrace, desarrollada de forma nativa en Android Studio con Kotlin, Jetpack Compose y persistencia local en SQLite mediante Room.

|Tecnología o Lenguaje|Guía de estilo|
|:----|:----|
| Kotlin|[Android Kotlin Style Guide][kotlin-android]|
| Kotlin|[Kotlin Coding Conventions][kotlin]|
| Jetpack Compose|[Compose API Guidelines][compose]|
| Material Design 3|[Material Design 3][material]|
| Arquitectura (MVVM)|[Guide to App Architecture][android-arch]|
| Calidad de la app|[Core App Quality Guidelines][app-quality]|
| SQLite|[SQLite SQL Language Reference][sqlite]|
| Room (ORM sobre SQLite)|[Room Persistence Library][room]|
| Retrofit|[Retrofit Documentation][retrofit]|
| Coil|[Coil for Jetpack Compose][coil]|
| Gherkin|[Gherkin Reference][gherkin]|

***Nomenclatura general (Kotlin)***

| Elemento | Convención | Ejemplo |
|:----|:----|:----|
| Clases e interfaces | PascalCase | `BatchRepository`, `EquipmentApiService` |
| Data classes de dominio | PascalCase, sustantivo singular | `Batch`, `Equipment`, `Laboratory` |
| Activities | PascalCase + sufijo `Activity` | `MainActivity` |
| ViewModels | PascalCase + sufijo `ViewModel` | `BatchListViewModel` |
| Repositorios | PascalCase + sufijo `Repository` | `EquipmentRepository` |
| Funciones y métodos | camelCase, con verbo | `getBatchById()`, `registerEquipment()` |
| Variables y propiedades | camelCase | `laboratoryId`, `selectedPlanCode` |
| Propiedades de estado privadas | camelCase con prefijo `_` | `_uiState` / `uiState` |
| Constantes (`const val`) | SCREAMING_SNAKE_CASE | `API_BASE_URL`, `DATABASE_NAME` |
| Paquetes | minúsculas, sin guiones ni guiones bajos | `com.bevtrace.app.batches.presentation` |
| Archivos Kotlin | PascalCase, igual a la clase principal | `BatchEntity.kt`, `BatchListScreen.kt` |

***Nomenclatura de interfaz de usuario (Jetpack Compose)***

| Elemento | Convención | Ejemplo |
|:----|:----|:----|
| Funciones `@Composable` | PascalCase, sustantivo | `BatchCard()`, `EquipmentList()` |
| Pantallas completas | PascalCase + sufijo `Screen` | `LoginScreen()`, `BatchDetailScreen()` |
| Previews | PascalCase + sufijo `Preview`, privadas | `private fun BatchCardPreview()` |
| Tema de la aplicación | PascalCase + sufijo `Theme` | `BevTraceTheme` |
| Estado de UI | PascalCase + sufijo `UiState` | `BatchListUiState` |
| Rutas de navegación | camelCase o constantes | `batchDetail/{batchId}` |
| Parámetros de eventos | camelCase con prefijo `on` | `onBatchClick`, `onSaveClick` |

***Nomenclatura de recursos Android***

| Elemento | Convención | Ejemplo |
|:----|:----|:----|
| Strings | snake_case con contexto | `batch_list_title`, `error_invalid_email` |
| Drawables e íconos | snake_case con prefijo | `ic_batch`, `img_logo` |
| Colores (tema Material 3) | camelCase en `Color.kt` | `PrimaryLight`, `SurfaceDark` |
| Archivos de traducción | carpetas por idioma | `values/strings.xml` (ES), `values-en/strings.xml` (EN) |

***Nomenclatura de comunicación HTTP (Retrofit)***

| Elemento | Convención | Ejemplo |
|:----|:----|:----|
| Interfaces de servicio | PascalCase + sufijo `ApiService` | `BatchApiService` |
| Cliente Retrofit | `object` PascalCase + sufijo `Client` | `RetrofitClient` |
| DTOs de request/response | PascalCase + sufijo `Request` / `Response` | `SignInRequest`, `BatchResponse` |
| Campos JSON | `@SerializedName` con el nombre del backend | `@SerializedName("laboratory_id") val laboratoryId` |
| Rutas | kebab-case, recursos en plural | `@GET("api/v1/batches/{batchId}")` |

***Nomenclatura de base de datos (SQLite / Room)***

| Elemento | Convención | Ejemplo |
|:----|:----|:----|
| Nombre de la base de datos | snake_case con extensión `.db` | `bevtrace.db` |
| Clase de base de datos | PascalCase + sufijo `Database` | `AppDatabase` |
| Entidades | PascalCase + sufijo `Entity` | `BatchEntity`, `EquipmentEntity` |
| DAOs | PascalCase + sufijo `Dao` | `BatchDao`, `EquipmentDao` |
| Tablas | snake_case en plural | `batches`, `equipments`, `laboratories` |
| Columnas | snake_case | `batch_code`, `created_at` |
| Clave primaria | `id` | `@PrimaryKey(autoGenerate = true) val id: Int` |
| Claves foráneas | `<entidad_singular>_id` | `laboratory_id`, `batch_id` |
| Tablas asociativas (N:M) | snake_case con ambas entidades | `batch_equipments` |
| Clases de relación | PascalCase `<Padre>With<Hijos>` | `BatchWithEquipments`, `LaboratoryWithBatches` |
| Type converters | PascalCase + sufijo `Converters` | `DateConverters` |
| Índices | `idx_<tabla>_<columna>` | `idx_batches_laboratory_id` |
| Columnas booleanas | prefijo `is_` / `has_` | `is_active`, `has_alerts` |
| Fechas | sufijo `_at` (epoch en milisegundos) | `created_at`, `updated_at` |
| Palabras reservadas SQL | MAYÚSCULAS | `SELECT * FROM batches WHERE id = :batchId` |

***Nomenclatura de preferencias (DataStore)***

| Elemento | Convención | Ejemplo |
|:----|:----|:----|
| Nombre del DataStore | snake_case | `user_settings` |
| Claves | SCREAMING_SNAKE_CASE + sufijo `_KEY` | `SELECTED_LANGUAGE_KEY`, `LABORATORY_ID_KEY` |

**Convenciones de la aplicación Android**

- Uso de Kotlin como lenguaje del proyecto.
- Interfaz construida con Jetpack Compose y componentes de Material Design 3 (Scaffold, TopAppBar, Card, LazyColumn, FloatingActionButton).
- Arquitectura MVVM según la Guide to App Architecture: la UI observa el estado expuesto por el ViewModel y le envía eventos.
- Separación por bounded context dentro de `com.bevtrace.app`, con capas domain, data (local y remote) y presentation.
- Gestión de estado con `StateFlow` / `mutableStateOf` en ViewModels y state hoisting en los composables; los ViewModels no se pasan a composables hoja, solo datos y eventos.
- Uso de corrutinas (`viewModelScope`, funciones `suspend`) para operaciones de red y base de datos fuera del hilo principal.
- Uso de repositorios como única fuente de verdad, coordinando datos locales (Room) y remotos (Retrofit).
- Uso de Retrofit con convertidor Gson para el consumo de la API REST, y Coil (`AsyncImage`) para la carga de imágenes remotas.
- Uso de DataStore para preferencias simples (idioma, laboratorio seleccionado, sesión), en lugar de SharedPreferences.
- Declaración de permisos en `AndroidManifest.xml` y solicitud en tiempo de ejecución de los permisos peligrosos.
- Uso de `dp` para dimensiones y espaciados (múltiplos de 8dp), `sp` para textos y áreas táctiles mínimas de 48dp.
- Diseño adaptativo basado en Window Size Classes (Compact, Medium, Expanded) y soporte de tema claro/oscuro.
- Uso de archivos `strings.xml` en `values/` y `values-en/` para soporte bilingüe ES/EN; no se usan textos fijos en los composables.
- Uso de nombres en inglés para clases, entidades, recursos y paquetes.
- Uso de KDoc para clases y funciones públicas relevantes.

**Convenciones de persistencia local (SQLite / Room)**

- Uso de Room como capa de abstracción sobre SQLite, con validación de consultas en tiempo de compilación.
- Procesamiento de anotaciones de Room con KSP (`ksp("androidx.room:room-compiler:...")`).
- Una entidad (`@Entity`) por tabla, con nombre de tabla explícito en plural y snake_case: `@Entity(tableName = "batches")`.
- Uso de `@ColumnInfo(name = "...")` para mapear propiedades camelCase a columnas snake_case.
- DAOs (`@Dao`) con funciones `suspend` para operaciones únicas y `Flow` para consultas reactivas.
- Uso de `@Insert(onConflict = OnConflictStrategy.REPLACE)`, `@Update` y `@Delete` para operaciones CRUD simples, y `@Query` con parámetros de vinculación (`:batchId`) para consultas personalizadas.
- Relaciones 1:N mediante `@Embedded` y `@Relation`, y relaciones N:M mediante entidades asociativas con claves primarias compuestas.
- Uso de `@TypeConverter` para tipos no soportados por SQLite (por ejemplo, `Date` a `Long`).
- Instancia única de `AppDatabase` (patrón singleton) y versionado del esquema con `Migration` al modificar tablas.
- Uso de mappers para transformar entidades de base de datos y DTOs remotos en modelos de dominio.



### 4.1.4. Software Deployment Configuration

En esta sección se describe la configuración necesaria para desplegar los productos de BevTrace: la Landing Page, publicada en GitHub Pages.

#### 1. Landing Page – HTML, CSS y JavaScript

***Repositorio de Código Fuente***

La Landing Page se implementa empleando únicamente HTML, CSS y JavaScript nativo. Todos los archivos del proyecto deben almacenarse en un repositorio en GitHub, asegurando que el archivo **`index.html`** se ubique en la raíz del repositorio (`/`). Esto es indispensable para que GitHub Pages lo reconozca automáticamente como punto de entrada del sitio.

***Activación de GitHub Pages***

1. Acceder al repositorio en GitHub.
2. Ir a la pestaña **Settings**.
3. En el menú lateral, seleccionar la opción **Pages**.
4. En **Build and deployment**, configurar:
   - Source: `Deploy from a branch`
   - Rama: `main`
   - Carpeta: `/ (root)`
5. Guardar los cambios.

***Publicación***

Tras guardar la configuración, GitHub generará de forma automática una URL pública donde estará disponible la Landing Page. El formato de la URL es:

https://<usuario>.github.io/<repositorio>/

***Actualizaciones***

Cualquier commit realizado en la rama `main` será desplegado automáticamente en la página publicada, sin necesidad de pasos adicionales. La actualización puede tardar unos minutos en reflejarse.

## 4.2. Landing Page & Mobile Application Implementation

### 4.2.1. Sprint 1

#### 4.2.1.1. Sprint Planning 1

A través de una reunión en la plataforma Discord, se planteó el inicio del Sprint 1. Durante la sesión se discutieron los objetivos principales, el cronograma de trabajo y la distribución de tareas para el desarrollo de la presencia digital de la startup.

| Sprint #                         | Sprint 1                                                                                                                                                                                          |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background**   |                                                                                                                                                                                                   |
| Date                             | 2026-10-05                                                                                                                                                                                        |
| Time                             | 09:30 pm (GMT-5)                                                                                                                                                                                  |
| Location                         | Modalidad remota mediante la plataforma Discord                                                                                                                                                   |
| Prepared By                      | Howard Robles, Guillermo Arturo                                                                                                                                                                   |
| Attendees (to planning meeting)  | Costa Morales, Christofer William <br /> Howard Robles, Guillermo Arturo <br /> PHuaman Gallardo, Bruno Aldair <br /> Miraval Pomalaya, Rodrigo Jesus <br /> Ramirez Cabrera, Kenyi Efrain <br /> |
| Sprint n-1 Review Summary        | No hubo sprint anterior                                                                                                                                                                           |
| Sprint n-1 Retrospective Summary | No hubo sprint anterior                                                                                                                                                                           |
| **Sprint Goal & User Stories**   |                                                                                                                                                                                                   |
| Sprint 1 Goal                    | Nuestro enfoque es establecer las bases del proyecto: dar a los VISITANTES una landing page que presente la propuesta de valor de Rutana, permitir a los ADMINISTRADORES registrarse, crear su organización, contratar una suscripción e iniciar sesión de forma segura, y brindar al equipo de desarrollo una arquitectura, un repositorio y un entorno de despliegue definidos sobre los cuales construir los siguientes incrementos.  Creemos que esto ofrece a los visitantes, una primera impresión clara de cómo Rutana resuelve la falta de trazabilidad y los procesos manuales en el transporte de carga; a los administradores, un acceso seguro y un proceso de incorporación simple que genera confianza desde el primer contacto; y al equipo de desarrollo, una base técnica ordenada (bounded contexts IAM y Suscriptions) que reduce el retrabajo y facilita la colaboración.  Esto se confirmará cuando: la landing page esté publicada y accesible; los administradores puedan registrarse, crear una organización, activar una suscripción y gestionar sus sesiones y usuarios; y el equipo cuente con el repositorio, la arquitectura base y el flujo de despliegue operativos y validados por el Product Owner.                                                                                                                                                                                                 |
| Sprint 1 Velocity                | 15                                                                                                                                                                                                  |
| Sum of Story Points              | 15                                                                                                                                                                                                 |

#### 4.2.1.2. Aspect Leaders and Collaborators

Durante el Sprint 1, se ha consolidado la integración final de los módulos principales del frontend y backend de Rutana.

Con el fin de mantener una coordinación efectiva y una comunicación fluida entre los integrantes del equipo, se estructuró la matriz de liderazgo y colaboración (LACX), donde se asignó un líder (L) encargado de cada funcionalidad y colaboradores (C) que brindan apoyo en su implementación.

| Team Member (Last Name, First Name) | GitHub Username       | IAM | Suscriptions | Fleet | CRM | Planning | 
|:------------------------------------|:----------------------|:----|:-------------|:------|:----|:---------|
| Costa Morales, Christofer William   | miniChorri            | L  | C | C | C | C |
| Howard Robles, Guillermo Arturo     | GuillermoPromac       | C  | L | C | C | C |
| Huaman Gallardo, Bruno Aldair       | BrunoHG10             | C  | C | L | C | C |
| Miraval Pomalaya, Rodrigo Jesus     | RodMiraval            | C  | C | C | L | C |
| Ramirez Cabrera, Kenyi Efrain       | Kenyi15upc            | C  | C | C | C | L |

#### 4.2.1.3. Sprint Backlog 1

El objetivo principal de este Sprint es consolidar la experiencia de usuario en los módulos de IAM y Suscriptions, asegurando que los visitantes puedan acceder a la landing page. 

<img src="assets/images/cap4/Sprint-Blacklog-1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

| Work-item / Task | Description                                              | Estimation (hours) | 
|------------------|----------------------------------------------------------|--------------------|
| US01-01          | Crear endpoint de registro de cuenta                     | 2                  | 
| US01-02          | Validar datos de entrada y manejar errores 400           | 1                  |
| US01-03          | Implementar formulario de registro en el frontend        | 2                  | 
| US06-01          | Definir modelo de planes y suscripciones                 | 2                  | 
| US06-02          | Crear endpoint para suscribirse a un plan                | 2                  | 
| US06-03          | Implementar vista de selección de planes                 | 2                  | 
| US08-01          | Fix bad request 400 on profile creation                  | 1                  |
| US08-02          | Integrate profile context fixes                          | 1                  | 
| US08-03          | Crear endpoint para asignar personal                     | 2                  | 
| US09-01          | Crear modelo y endpoint de registro de clientes          | 2                  | 
| US09-02          | Implementar formulario de registro de clientes           | 2                  | 
| US10-01          | Crear endpoints de listar, editar y eliminar clientes    | 2                  | 
| US10-02          | Implementar vista de listado y gestión de clientes       | 2                  | 
| US10-03          | Crear modelo y endpoint de ubicaciones                   | 2                  | 
| US10-04          | Asignar ubicación a un cliente                           | 1                  | 
| US10-05          | Implementar formulario de ubicación en el frontend       | 2                  | 
| US17-01          | Crear modelo y endpoint de registro de vehículos         | 2                  | 
| US17-02          | Implementar formulario de registro de vehículo           | 2                  | 
| US23-01          | Integrar servicio de mapas para calcular la ruta         | 3                  | 
| US23-02          | Implementar vista previa de la ruta en el frontend       | 3                  | 

#### 4.2.1.4. Development Evidence for Sprint Review

**Landing page:**

Se ha creado la primera version del landing page.

| Repository                                        | Branch                             | Commit Id | Commit Message                                                                       | Commit Message Body                                                                  | Commited on (Date) |
|---------------------------------------------------|------------------------------------|-----------|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|--------------------|
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | main                               | 78c0224   | feat: added readme file                                                              | Creación del archivo Readme del proyecto.                                            | 07/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/Navbar-Home                | 4ef605a   | feat: added html and css files with home and navbar sections                         | Creación de los archivos HTML y CSS con las secciones Home y barra de navegación.    | 07/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/Navbar-Home                | 0df4f46   | feat: added initial css structure for root                                           | Definición de la estructura inicial de estilos CSS (variables raíz).                 | 07/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/Navbar-Home                | 0586f2b   | feat: Added the css for buttons                                                      | Incorporación de los estilos CSS para los botones.                                   | 07/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/Navbar-Home                | 32283d3   | feat: added the CSS for desktop navbar and menu for mobile view                      | Estilos de la barra de navegación en escritorio y del menú para vista móvil.         | 07/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | develop                            | 6d96a25   | Merge branch 'feature/Navbar-Home' into develop                                      | Integración de la funcionalidad Navbar-Home en la rama develop.                      | 07/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | main                               | e35444f   | Merge branch 'release/0.1.0'                                                         | Publicación de la versión 0.1.0 de la landing page.                                  | 07/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/about-us_&_features        | 6a67bf1   | feat: add features and about us sections to index.html                               | Incorporación de las secciones Características y Sobre nosotros al index.html.       | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/about-us_&_features        | a521240   | feat: add CSS styles for sections, hero, features, and about us                      | Estilos CSS de las secciones, el hero, las características y Sobre nosotros.         | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/about-us_&_features        | afd6628   | feat: update feature images in index.html and add main.js file                       | Actualización de las imágenes de características y creación del archivo main.js.     | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | develop                            | 0518678   | Merge pull request #1 from PlaceHolder-13986/feature/about-us_&_features             | Integración mediante Pull Request #1 de las secciones Sobre nosotros y Características. | 09/10           |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/testimonials-and-footer    | b0b3da0   | feat(landing): add testimonials section markup                                       | Estructura HTML de la sección de testimonios.                                        | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/testimonials-and-footer    | b7aaa23   | feat(landing): add footer markup and main.js script tag                              | Estructura HTML del pie de página y enlace al script main.js.                        | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/testimonials-and-footer    | 6a4511b   | style(landing): add testimonials and footer styles                                   | Estilos CSS de las secciones de testimonios y pie de página.                         | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/testimonials-and-footer    | 2ed224a   | feat(landing): add footer year script                                                | Script para generar dinámicamente el año del copyright en el pie de página.          | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/testimonials-and-footer    | d100088   | chore(landing): add testimonial avatar placeholders                                  | Avatares de relleno (placeholders) para los testimonios.                             | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | develop                            | 46e686d   | Merge pull request #2 from PlaceHolder-13986/feature/testimonials-and-footer         | Integración mediante Pull Request #2 de los testimonios y el pie de página.          | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/OurTeam-Plans              | 601fdc7   | feat: Added the Our Team section with his css style                                  | Sección Nuestro equipo con sus estilos CSS.                                          | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/OurTeam-Plans              | 85caec3   | feat: add the Plans section to the landing page                                      | Incorporación de la sección Planes a la landing page.                                | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/OurTeam-Plans              | 03ea64a   | feat: Added the scripts for the Landing Page                                         | Scripts de la landing page (menú móvil, enlaces activos y comportamiento del scroll). | 09/10             |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | develop                            | 5d7c9b3   | Merge branch 'feature/OurTeam-Plans' into develop                                    | Integración de las secciones Nuestro equipo y Planes en develop.                     | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | main                               | bb0f791   | Merge branch 'release/0.2.0'                                                         | Publicación de la versión 0.2.0 de la landing page.                                  | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/deployment                 | a1659d9   | feat: add develop team.                                                              | Incorporación de los datos del equipo de desarrollo.                                 | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/deployment                 | 81f5ffd   | feat: add hero image.                                                                | Incorporación de la imagen principal (hero).                                         | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/deployment                 | 2388952   | feat: update team member images and details.                                         | Actualización de las fotos y los datos de los integrantes del equipo.                | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/deployment                 | b5d159f   | feat: enhance responsive styles for hero, features, team, and plans sections.        | Mejora de los estilos responsivos de las secciones hero, características, equipo y planes. | 09/10        |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/deployment                 | d768998   | feat: add .gitignore to exclude ide configuration files.                             | Archivo .gitignore para excluir los archivos de configuración del IDE.               | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | develop                            | 100f58a   | Merge branch 'feature/deployment' into develop.                                      | Integración de la funcionalidad de despliegue en develop.                            | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | main                               | 12f0bb4   | Merge branch 'release/0.2.1' into main                                               | Publicación de la versión 0.2.1 en la rama principal.                                | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/deployment                 | 3c32a28   | feat: update readme.md with project description, features, technologies, and installation instructions. | Readme con la descripción, características, tecnologías e instrucciones de instalación. | 09/10      |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | develop                            | 1d47981   | Merge branch 'feature/deployment' into develop.                                      | Integración de la actualización del Readme en develop.                               | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | main                               | 4f9a80d   | Merge branch 'release/0.3.0' into main                                               | Publicación de la versión 0.3.0 en la rama principal.                                | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | feature/deployment                 | 0764e1d   | feat: translate readme.md to spanish and update project details.                     | Traducción del Readme al español y actualización de los detalles del proyecto.       | 09/10              |
| upc-pre-202610-1asio0730-10215-Rutana-LandingPage | main                               | 307e988   | Merge branch 'release/0.3.1' into main                                               | Publicación de la versión 0.3.1 en la rama principal.                                | 09/10              |
---


#### 4.2.1.5. Testing Suite Evidence for Sprint Review

No se realizaron pruebas unitarias ni de integración durante este sprint, ya que el enfoque principal fue establecer la base del proyecto y garantizar la funcionalidad esencial de la landing page y los módulos de IAM y Suscriptions. Las pruebas se planificarán para los próximos sprints, una vez que se hayan consolidado las funcionalidades básicas y se cuente con un entorno más estable para realizar pruebas exhaustivas.

#### 4.2.1.6. Execution Evidence for Sprint Review

A continuación, se muestra un video con los avances realizados durante el Sprint 1.

Video del sprint1:

<img src="assets/images/cap4/landingpage-rutana-video-1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

Enlace del video: [Video Sprint1](https://youtu.be/oKpfKZ_0Ujc)

Duración: 0:00 - 1:21

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

Durante este sprint comenzó con el desarrollo del landing page, asi que como de la aplicación móvil.

A su vez se completó el deployment del landing page y de la aplicación móvil, asegurando que ambos estén accesibles y funcionando correctamente.

Descripción del Logro:

- Se desarrolló la landing page.
- Se desarrolló la aplicación móvil.
- Se establecieron los líderes de cada módulo y se asignaron colaboradores para garantizar una implementación eficiente.
- Se realizó la integración de los módulos de IAM y Suscriptions.
- Se completó la implementación de la landing page y de la aplicación móvil, asegurando que ambos estén accesibles y funcionando correctamente.

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

Durante este sprint, se realizó el correcto despliegue de la Landing Page en render, asegurando que los servicios estén accesibles y funcionando correctamente.

***LandingPage***

1. Se seleccionó la creación de un nuevo proyecto en Render el cual será una página estática.

<img src="assets/images/cap4/Deployment-landing-1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

2. Se configuró el proyecto con la URL del repositorio de GitHub y se estableció la rama `main` como fuente de despliegue.

<img src="assets/images/cap4/Deployment-landing-2.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

3. Se estableció la carpeta raíz del proyecto como la ubicación de los archivos de la landing page.

<img src="assets/images/cap4/Deployment-landing-3.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

4. Se completó el despliegue de la landing page, y se verificó que esté accesible a través de la URL proporcionada por Render.

<img src="assets/images/cap4/Deployment-landing-4.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

#### 4.2.1.9. Team Collaboration Insights during Sprint

Se crearon ramas específicas para cada actions (feature/[actions-entite-command/query]), permitiendo un trabajo paralelo organizado.

Cada miembro del equipo asumió la responsabilidad de desarrollar una o más secciones del Landing page y app web. Se realizaron commits frecuentes, registrando avances de manera continua y detallada. Las funcionalidades desarrolladas se integraron mediante Pull Requests hacia la rama develop con ayuda de la herramienta GitFlowHelper. Se mantuvo una comunicación constante mediante la plataforma Discord para coordinar avances y resolver dudas en tiempo real. Se aplicaron buenas prácticas de programación, control de versiones y colaboración en equipo.

***Landing Page***

**Analíticos de colaboración**

Permite visualizar y analizar la participación del equipo en tareas colaborativas, identificando el nivel de actividad y compromiso de cada miembro para optimizar la coordinación y la productividad.

<img src="assets/images/cap4/Analytics_Colaborations_Landing_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

**Analíticos de commits de GitHub**

Muestra el historial y frecuencia de commits realizados en GitHub, ayudando a evaluar el ritmo de desarrollo, la contribución individual y detectar posibles cuellos de botella en el flujo de trabajo.

<img src="assets/images/cap4/Analytics_Commitss_Landing_1.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

### 4.2.2. Sprint 2

#### 4.2.2.1. Sprint Planning 2

| Sprint # | Sprint 2 |
| --- | --- |
| **Sprint Planning Background** | |
| Date | 2026-10-18|
| Time | 09:30 (GMT-5) |
| Location | Modalidad remota mediante la plataforma Discord |
| Prepared By | Howard Robles, Guillermo Arturo |
| Attendees (to planning meeting) | Costa Morales, Christofer William <br /> Howard Robles, Guillermo Arturo <br /> PHuaman Gallardo, Bruno Aldair <br /> Miraval Pomalaya, Rodrigo Jesus <br /> Ramirez Cabrera, Kenyi Efrain <br />|
| Sprint n-1 Review Summary | Se presentó la primera versión de la landing page de Rutana y se documentó su despliegue en Render. También se reportó el inicio del desarrollo de la aplicación móvil. |
| Sprint n-1 Retrospective Summary | Pendiente de registrar los acuerdos de la retrospectiva. El informe del Sprint 1 indica que las pruebas unitarias y de integración quedaron pendientes. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | Permitir que el **administrador** planifique y publique una ruta diaria de transporte de carga, y que el **conductor asignado** consulte su ruta, registre el resultado de las entregas y cierre el recorrido desde la aplicación móvil. Esto permitirá al administrador preparar los viajes y al conductor dejar constancia de las entregas realizadas o rechazadas. El objetivo se validará al demostrar que el administrador puede guardar la ruta en borrador, asignar un vehículo y puntos de entrega, y publicarla bloqueando la edición de los puntos. El conductor deberá poder consultar la ruta asignada, registrar una entrega realizada y otra rechazada con motivo, y cerrar el viaje. También se verificará el escenario de cierre con entregas pendientes previsto en el Product Backlog. |
| Sprint 1 Velocity | 15 puntos, según el Sprint Planning 1 |
| Sum of Story Points | 16 puntos en la selección propuesta para el Sprint 2 |

#### 4.2.2.2. Aspect Leaders and Collaborators

Durante el Sprint 2, se ha consolidado la integración final de los módulos principales del frontend y backend desarrollado en flutter.

Con el fin de mantener una coordinación efectiva y una comunicación fluida entre los integrantes del equipo, se estructuró la matriz de liderazgo y colaboración (LACX), donde se asignó un líder (L) encargado de cada funcionalidad y colaboradores (C) que brindan apoyo en su implementación.

| Team Member (Last Name, First Name) | GitHub Username       | IAM | Suscriptions | Fleet | CRM | Planning | 
|:------------------------------------|:----------------------|:----|:-------------|:------|:----|:---------|
| Costa Morales, Christofer William   | miniChorri            | L  | C | C | C | C |
| Howard Robles, Guillermo Arturo     | GuillermoPromac       | C  | L | C | C | C |
| Huaman Gallardo, Bruno Aldair       | BrunoHG10             | C  | C | L | C | C |
| Miraval Pomalaya, Rodrigo Jesus     | RodMiraval            | C  | C | C | L | C |
| Ramirez Cabrera, Kenyi Efrain       | Kenyi15upc            | C  | C | C | C | L |

#### 4.2.2.3. Sprint Backlog 2

Durante el Sprint 2 se desarrolló la base de la aplicación móvil de Rutana y se incorporaron la gestión de usuarios, las pantallas de inicio e inicio de sesión, la gestión de viajes y el módulo de vehículos y equipos. Los cambios de `feature/shared`, `feature/IAM`, `feature/planning` y `feature/vehicles` se integraron en `develop`. El historial registra también la incorporación de las versiones `0.1`, `0.2.1` y `0.3.1` a `main`.

| ID | Historia de usuario del Product Backlog | Story Points |
| --- | --- | ---: |
| US20 | Crear una ruta en borrador | 3 |
| US19 | Publicar ruta bloquea edición | 3 |
| US25 | Visualizar rutas asignadas | 5 |
| US21 | Transportista actualiza estado de entrega | 3 |
| US22 | Cierre de ruta con y sin pendientes | 2 |

***App Mobile***

#### 4.2.2.4. Development Evidence for Sprint Review

**Aplicación móvil Flutter**

Durante el Sprint 2 se desarrolló la base de la aplicación móvil de Rutana y se incorporaron la gestión de usuarios, las pantallas de inicio e inicio de sesión, la gestión de viajes y el módulo de vehículos y equipos. Los cambios de `feature/shared`, `feature/IAM`, `feature/planning` y `feature/vehicles` se integraron en `develop`. El historial registra también la incorporación de las versiones `0.1`, `0.2.1` y `0.3.1` a `main`.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| Rutana-App-Mobile-Flutter | Por confirmar | `b178410` | chore: create base project on flutter | Creación de la estructura inicial del proyecto Flutter. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/shared` | `edca79a` | feat: added the database helper and dependencies to use sqflite y path | Incorporación del componente de acceso a la base de datos local y de las dependencias `sqflite` y `path`. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/shared` | `5bbf069` | feat: added the colors and theme for the app | Definición de la paleta de colores y del tema visual de la aplicación. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/shared` | `6a0e251` | feat: added the widgets we are gonna use for the app | Incorporación de widgets reutilizables para las pantallas de la aplicación. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/shared` → `develop` | `2306af6` | Merge branch 'feature/shared' into develop | Integración de la persistencia local, el tema y los widgets compartidos en `develop`. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/IAM` | `c8283db` | feat: added the iam domain and data for users and added android | Incorporación de las capas de dominio y datos para los usuarios del módulo IAM, así como de la configuración para Android. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/IAM` | `b02fcc1` | feat: added the home screen | Incorporación de la pantalla principal de la aplicación. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/IAM` | `df802e8` | feat: updated the dart and dependency | Actualización de la configuración de Dart y de las dependencias del proyecto. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/IAM` → `develop` | `df95c3c` | Merge branch 'feature/IAM' into develop | Integración de la rama de identidad y acceso en `develop`. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `release/0.1` → `main` | `fa10103` | Merge branch 'release/0.1' into main | Incorporación de la versión `0.1` de la aplicación a la rama principal. | 11/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/planning` | `dac4d67` | feat: enhance home and login screens with improved navigation and UI updates. | Mejoras en la navegación y en la interfaz de las pantallas principal y de inicio de sesión. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/planning` | `63f2965` | feat(routes): add routes screen with trip management functionality. | Incorporación de la pantalla de rutas con funciones de gestión de viajes. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/planning` → `develop` | `2e35871` | Merge branch 'feature/planning' into develop. | Integración de la planificación de rutas y la gestión de viajes en `develop`. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `release/0.2.1` → `main` | `2e6aa15` | Merge branch 'release/0.2.1' into main | Incorporación de la versión `0.2.1` a la rama principal. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/vehicles` | `a2f2167` | feat(vehicles): integrate fleet management functionality with vehicle and crew handling. | Incorporación de la gestión de flota, vehículos y equipos de trabajo. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `feature/vehicles` → `develop` | `64575ab` | Merge branch 'feature/vehicles' into develop. | Integración del módulo de vehículos y equipos en `develop`. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `release/0.3.1` → `main` | `0b3e525` | Merge branch 'release/0.3.1' into main | Incorporación de la versión `0.3.1` a la rama principal. | 12/11/2026 |
---

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

Se implementaron pruebas automatizadas para el módulo **Vehículos y equipos** de Qoritech, relacionadas con las historias de administración de vehículos, equipos y asignación de recursos en Routes.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| Rutana-App-Mobile-Flutter | Por confirmar | `0a3a813` | feat(fleet): add feature file for vehicle and crew scenarios in Spanish. | Creación del archivo `.feature` con escenarios en español para la gestión de vehículos y equipos de trabajo. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | Por confirmar | `2a83cbb` | feat(fleet): add bdd test implementation for fleet feature scenarios in Spanish. | Implementación de las pruebas BDD correspondientes a los escenarios del módulo de flota escritos en español. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | Por confirmar | `6a0f836` | feat(fleet): add test fixtures for user and vehicle creation. | Incorporación de datos de prueba reutilizables para crear usuarios y vehículos. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | Por confirmar | `185b297` | feat(fleet): add unit tests for vehicle and crew management functionalities. | Incorporación de pruebas unitarias para las funcionalidades de gestión de vehículos y equipos de trabajo. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | Por confirmar | `bf0b560` | feat(fleet): implement BDD step definitions for vehicle and crew management scenarios. | Implementación de las definiciones de pasos que vinculan los escenarios de gestión de vehículos y equipos con el código de las pruebas BDD. | 12/11/2026 |

#### 4.2.2.6. Execution Evidence for Sprint Review

A continuación, se muestra un video con los avances realizados durante el Sprint 2.

Video del sprint2:

<img src="assets/images/cap4/execution-evidence-2.png" alt="cap5" style="height: 500px !important; width: 700px !important;">

Enlace del video: [Video Sprint2]()

Duración: 0:00 - 

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 2 se desarrolló la base de la aplicación móvil de Rutana en Flutter. Se incorporaron el acceso por roles, la gestión de rutas y viajes, y el módulo de vehículos y equipos de trabajo.

**Descripción del logro**

- Se configuró la base de datos local SQLite para almacenar los usuarios y se crearon componentes visuales reutilizables.
- Se implementaron el registro y el inicio de sesión para los roles de administrador y conductor, junto con la navegación desde la pantalla principal.
- Se desarrolló el módulo de rutas para crear viajes en borrador, asignar un vehículo y un conductor, publicar la ruta y confirmar el despacho.
- Se incorporó el registro de entregas completas, parciales o fallidas por parada, así como el reporte de incidentes y el cierre del viaje.
- Se integró el módulo de flota para gestionar vehículos y equipos de trabajo.
- Se añadieron pruebas unitarias, datos de prueba reutilizables y escenarios BDD para la gestión de vehículos y equipos.

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

#### 4.2.2.9. Team Collaboration Insights during Sprint

### 4.2.3. Sprint 3

#### 4.2.3.1. Sprint Planning 3

| Sprint # | Sprint 3 |
| --- | --- |
| **Sprint Planning Background** | |
| Date | 30/12/2026 |
| Time | 09:30 (GMT-5) |
| Location | Modalidad remota mediante Discord |
| Prepared By | Equipo Rutana |
| Attendees | Costa Morales, Christofer William <br /> Howard Robles, Guillermo Arturo <br /> Huaman Gallardo, Bruno Aldair <br /> Miraval Pomalaya, Rodrigo Jesus <br /> Ramirez Cabrera, Kenyi Efrain |
| Sprint n-1 Review Summary | Durante el Sprint 2 se desarrolló la base de la aplicación móvil, incluyendo la gestión de usuarios, inicio de sesión, perfil, rutas, vehículos, equipos e incidencias. Además, se integraron los módulos principales del frontend y se inició la conexión con el backend. |
| Sprint n-1 Retrospective Summary | Se acordó continuar con la integración completa entre Flutter y el backend, reforzar las pruebas automatizadas, completar la sincronización de las funcionalidades principales y preparar el despliegue de la aplicación y sus servicios. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | Completar e integrar las funcionalidades principales de Rutana entre la aplicación móvil y el backend REST. El equipo trabajará en la autenticación y gestión de usuarios, organizaciones, flota, rutas, incidencias y perfil; además, desplegará los servicios y realizará pruebas que permitan validar el flujo completo de una empresa, desde el aprovisionamiento del administrador hasta la ejecución de los viajes. |
| Sum of Story Points | 58 puntos |

### 4.2.3.2. Aspect Leaders and Collaborators

Durante el Sprint 3, el equipo consolidó la integración completa de la aplicación Flutter con el backend REST y completó el despliegue de las funcionalidades principales. La colaboración se organizó mediante una matriz LACX, donde cada integrante lideró un componente y apoyó a los líderes de los demás componentes.

| Team Member (Last Name, First Name) | GitHub Username | IAM | Suscriptions | Fleet | CRM | Planning |
|:---|:---|:---:|:---:|:---:|:---:|:---:|
| Costa Morales, Christofer William | miniChorri | L | C | C | C | C |
| Howard Robles, Guillermo Arturo | GuillermoPromac | C | L | C | C | C |
| Huaman Gallardo, Bruno Aldair | BrunoHG10 | C | C | L | C | C |
| Miraval Pomalaya, Rodrigo Jesus | RodMiraval | C | C | C | L | C |
| Ramirez Cabrera, Kenyi Efrain | Kenyi15upc | C | C | C | C | L |

#### 4.2.3.3. Sprint Backlog 3

| # Orden | User Story Id | Título | Story Points |
|---:|---|---|---:|
| 4 | US01 | Crear cuenta | 3 |
| 5 | US02 | Ingreso a la plataforma | 3 |
| 6 | US03 | Creación de rol de equipo de transporte | 3 |
| 7 | US04 | Gestión de permisos | 3 |
| 8 | US05 | Gestión de roles del equipo de transporte | 3 |
| 11 | US08 | Asignación del personal | 3 |
| 12 | US09 | Registro de clientes | 2 |
| 13 | US10 | Gestión de clientes | 3 |
| 14 | US11 | Actualizar información de contacto | 2 |
| 15 | US12 | Crear ubicación y asignarla a un cliente | 3 |
| 16 | US13 | Reubicar una ubicación existente | 3 |
| 17 | US14 | Inhabilitar ubicación | 2 |
| 18 | US15 | Filtrar puntos por cliente en el mapa | 3 |
| 19 | US16 | Agregar/Quitar puntos en una ruta | 3 |
| 20 | US17 | Registrar vehículo | 2 |
| 21 | US18 | Inhabilitar vehículo | 2 |
| 26 | US23 | Vista previa de la ruta | 3 |
| 29 | US26 | Filtrar entregas por estado | 3 |
| 30 | US27 | Marcar entrega como completada | 3 |
| 31 | US28 | Rechazar entrega y registrar motivo | 3 |
| 32 | US29 | Asignación de flota a la ruta | 3 |

**Total: 58 Story Points.** Los puntos corresponden a las estimaciones originales del Product Backlog. La integración con el backend, las pruebas y el despliegue se describen en las secciones de evidencia correspondientes y no se suman como historias independientes, ya que el Product Backlog proporcionado no les asigna IDs ni Story Points específicos.

El equipo completó la integración REST de IAM, Suscriptions, Fleet, CRM y Planning. También incorporó almacenamiento seguro para el token de sesión y las incidencias locales, eliminó las dependencias obsoletas de SQLite, actualizó el perfil del usuario, corrigió los flujos de cierre de sesión y preparó el backend para su uso desde una base de datos MySQL desplegada.

#### 4.2.3.4. Development Evidence for Sprint Review

##### Aplicación móvil Flutter

Durante el Sprint 3 se realizó la integración final de Flutter con el backend desplegado. Se incorporaron el almacenamiento seguro, las operaciones HTTP, la gestión de sesiones, la actualización del perfil, el manejo de miembros de la organización y el almacenamiento local cifrado de incidencias.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | feat: integrate REST API for authentication and member management | Integración de autenticación y gestión de miembros mediante la API. | 03/12/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | feat(iam): add profile fetching, updating, and sign out API integration | Incorporación de consulta y actualización del perfil y cierre de sesión mediante el backend. | 03/12/2026 |
| Rutana-App-Mobile-Flutter | `fix/planning` → `develop` | Por confirmar | feat: add secure storage and HTTP dependencies | Incorporación de almacenamiento seguro y dependencias HTTP. | 03/12/2026 |
| Rutana-App-Mobile-Flutter | `fix/planning` → `develop` | Por confirmar | refactor(routes): relocate incident management to routes module | Fusión del módulo de incidencias con el módulo de rutas y persistencia local segura. | 03/12/2026 |
| Rutana-App-Mobile-Flutter | `main` | Por confirmar | feat: added the backend connection | Conexión final de la aplicación Flutter con el backend desplegado. | 06/12/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | refactor(home): update sign-out flow | Mejora del flujo de cierre de sesión y navegación. | 03/12/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | feat: update Android Gradle plugin and pubspec dependencies | Ajuste de configuración, plugins y dependencias del proyecto. | 02/12/2026 |

##### Backend ASP.NET

Durante el Sprint 3 se desplegó el backend y se configuró su conexión con una base de datos MySQL remota. También se incorporó la gestión de perfiles, el aprovisionamiento de administradores, la integración de verificación por correo y la actualización de los módulos IAM, Fleet y Planning.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Rutana-Backend | `main` | Por confirmar | feat: change default connection to use online mysql | Configuración de la conexión predeterminada hacia la base de datos MySQL remota. | 06/12/2026 |
| Rutana-Backend | `main` | Por confirmar | feat: deleted the default connection and token for deployment | Eliminación de datos sensibles o valores de ejemplo antes del despliegue. | 06/12/2026 |
| Rutana-Backend | `develop` | Por confirmar | feat(iam): add UpdateUserProfileCommand and update profile endpoint | Implementación del comando y del endpoint para actualizar el perfil autenticado. | 03/12/2026 |
| Rutana-Backend | `develop` | Por confirmar | feat(iam): add ProvisionAdministratorCommand | Incorporación del aprovisionamiento de organizaciones y cuentas administradoras. | 03/12/2026 |
| Rutana-Backend | `develop` | Por confirmar | feat(iam): enhance sign-up process with email verification | Incorporación de la verificación de correo en el registro. | 03/12/2026 |
| Rutana-Backend | `develop` | Por confirmar | feat(planning): refactor delivery and route team identifiers | Ajuste de identificadores utilizados por rutas, equipos y entregas. | 03/12/2026 |
| Rutana-Backend | `develop` | Por confirmar | feat(fleet): update JSON deserialization | Ajuste del manejo de ayudantes en los equipos. | 03/12/2026 |
| Rutana-Backend | `develop` | Por confirmar | refactor(validation): improve organization creation method | Mejora de la validación y creación de organizaciones. | 03/12/2026 |

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

Se implementaron pruebas unitarias, de widgets y pruebas BDD para validar las funcionalidades desarrolladas durante el Sprint 3. Las pruebas cubrieron perfil, incidencias, flota, equipos, rutas y gestión de usuarios.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | test(profile): add widget tests for profile screen functionality | Validación del perfil compartido entre la sesión y la pantalla principal. | 02/12/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | test: add incident flow tests | Prueba del reporte y seguimiento de incidencias en viajes. | 02/12/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | test(fleet): add vehicle and crew feature file | Definición de escenarios BDD de vehículos y equipos. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | test(fleet): add unit tests for vehicle and crew management | Incorporación de pruebas unitarias para la gestión de flota. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | test(fleet): implement BDD step definitions | Implementación de escenarios BDD en español para la gestión de vehículos y equipos. | 12/11/2026 |
| Rutana-App-Mobile-Flutter | `develop` | Por confirmar | test: add incident repository tests | Validación del almacenamiento local, aislamiento por organización y resolución de incidencias. | 03/12/2026 |

Las pruebas realizadas antes del cierre del Sprint 3 validaron:

- La consulta y actualización del perfil.
- El cierre de sesión y el aislamiento entre sesiones.
- El almacenamiento y aislamiento de incidencias por organización.
- La resolución de incidencias por roles con permisos de coordinación.
- La navegación entre el menú principal y las distintas operaciones.
- La integración de los repositorios con datos procedentes del backend REST.
- La generación satisfactoria de un APK Android de depuración.

También se registraron pruebas pendientes o incompatibles con versiones anteriores de la aplicación. Algunas pruebas unitarias continúan desarrollándose para adaptarse completamente a los métodos asincrónicos y a las respuestas REST actuales.

#### 4.2.3.6. Execution Evidence for Sprint Review

##### Ejecución del backend

Se ejecutó el backend desde ASP.NET Core y se verificó su comunicación con la base de datos remota MySQL.

Evidencias por incluir:

- Captura de Swagger mostrando los controladores de IAM, Suscriptions, Fleet, CRM y Planning.
![backend-execution-evidence-1.png](assets/images/cap4/backend-execution-evidence-1.png)

- Captura del registro exitoso de una organización y su administrador.
![backend-execution-evidence-2.png](assets/images/cap4/backend-execution-evidence-2.png)

- Captura del inicio de sesión y de la obtención del token JWT.
![backend-execution-evidence-3.png](assets/images/cap4/backend-execution-evidence-3.png)

- Captura de la consulta de usuarios de una organización.
![backend-execution-evidence-4.png](assets/images/cap4/backend-execution-evidence-4.png)





##### Ejecución de la aplicación móvil

Se compiló y probó la aplicación móvil Flutter usando sus repositorios REST.

Evidencias:

- Captura de inicio de sesión.

![alt text](assets/images/cap4/login_app.png)

- Captura del menú principal según el rol del usuario.

![alt text](assets/images/cap4/home_app.png)

- Captura del perfil y de su edición.

![alt text](assets/images/cap4/profile_app.png)

- Captura de la gestión de vehículos y equipos.

![alt text](assets/images/cap4/vehicles_app.png)


![alt text](assets/images/cap4/teams_app.png)

- Captura de la creación y publicación de una ruta.

![alt text](assets/images/cap4/route_locations_app.png)

![alt text](assets/images/cap4/route_teams_app.png)

![alt text](assets/images/cap4/routes_app.png)

- Captura de la consulta de rutas asignadas desde el perfil de conductor.

![alt text](assets/images/cap4/routes_driver_app.png)

![alt text](assets/images/cap4/profile_driver_app.png)


- Captura del registro de una incidencia.

![alt text](assets/images/cap4/incidents_app.png)

![alt text](assets/images/cap4/incident_create_app.png)


#### 4.2.3.7. Services Documentation Evidence for Sprint Review

##### IAM

Este bounded context administra identidades, autenticación y permisos de los usuarios.

| Método | Endpoint | Función |
|---|---|---|
| `POST` | `/api/v1/authentication/sign-in` | Verifica las credenciales, el estado activo y la verificación del correo; genera el token de autenticación. |
| `POST` | `/api/v1/authentication/sign-up` | Registra una cuenta pública con rol de conductor o vincula una cuenta existente a una invitación válida. |
| `GET` | `/api/v1/authentication/verify-email` | Verifica el correo mediante el token enviado al usuario. |
| `POST` | `/api/v1/authentication/resend-verification` | Solicita el reenvío de un enlace de verificación. |
| `GET` | `/api/v1/users/{id}` | Obtiene los datos de un usuario cuando pertenece a la misma organización que el solicitante. |
| `PUT` | `/api/v1/users/me/profile` | Actualiza el nombre, apellido y teléfono del usuario autenticado. |
| `GET` | `/api/v1/users/organization` | Lista los usuarios registrados dentro de la organización del solicitante. |
| `POST` | `/api/v1/users/provision-administrator` | Crea una organización y su cuenta administradora mediante aprovisionamiento controlado. |
| `PUT` | `/api/v1/users/{id}/role` | Cambia el rol de un usuario entre coordinador, conductor y ayudante. |
| `PATCH` | `/api/v1/users/{id}/access` | Activa o desactiva el acceso de un usuario sin eliminar su historial. |
| `DELETE` | `/api/v1/users/{id}/organization` | Retira al usuario de su organización y restablece su rol a `NotAssigned`. |
| `GET` | `/api/v1/users/by-email` | Busca un usuario por correo dentro de los límites de acceso permitidos. |
| `GET` | `/api/v1/invitations` | Lista las invitaciones asociadas al usuario autenticado. |
| `POST` | `/api/v1/invitations` | Crea una invitación para incorporar un coordinador, conductor o ayudante a la organización. |
| `GET` | `/api/v1/invitations/organization` | Lista las invitaciones enviadas por la organización. |
| `GET` | `/api/v1/invitations/{id}` | Obtiene la información de una invitación si el usuario tiene autorización. |
| `POST` | `/api/v1/invitations/{id}/accept` | Vincula al usuario invitado con la organización y el rol definidos en la invitación. |
| `DELETE` | `/api/v1/invitations/{id}/cancel` | Cancela una invitación pendiente. |

##### Suscriptions

Este bounded context administra las organizaciones y sus datos básicos.

| Método | Endpoint | Función |
|---|---|---|
| `POST` | `/api/v1/organization` | Crea una organización mediante la clave privada de aprovisionamiento del backend. |
| `GET` | `/api/v1/organization/{organizationId}` | Obtiene los datos de una organización autorizada. |

##### Fleet

Este bounded context administra vehículos y equipos de trabajo.

| Método | Endpoint | Función |
|---|---|---|
| `GET` | `/api/v1/vehicles` | Lista los vehículos de la organización autenticada. |
| `GET` | `/api/v1/vehicles/{vehicleId}` | Consulta un vehículo de la organización. |
| `POST` | `/api/v1/vehicles` | Registra un vehículo para la organización del administrador autenticado. |
| `PUT` | `/api/v1/vehicles/{vehicleId}` | Actualiza la información del vehículo. |
| `PATCH` | `/api/v1/vehicles/{vehicleId}/state` | Cambia el estado del vehículo entre habilitado y inactivo. |
| `GET` | `/api/v1/organizations/{organizationId}/vehicles` | Lista los vehículos de una organización, con filtro opcional por estado. |
| `GET` | `/api/v1/teams` | Lista los equipos y sus integrantes. |
| `POST` | `/api/v1/teams` | Crea un equipo formado por un conductor y ayudantes activos. |
| `PUT` | `/api/v1/teams/{teamId}` | Actualiza el nombre y la composición de un equipo. |
| `PATCH` | `/api/v1/teams/{teamId}/status` | Cambia el estado activo o inactivo del equipo. |

##### CRM

Este bounded context administra clientes y puntos o ubicaciones de entrega.

| Método | Endpoint | Función |
|---|---|---|
| `GET` | `/api/v1/clients` | Lista los clientes de la organización autenticada. |
| `POST` | `/api/v1/clients` | Registra un cliente. |
| `PUT` | `/api/v1/clients/{clientId}` | Actualiza los datos de un cliente. |
| `PATCH` | `/api/v1/clients/{clientId}/status` | Cambia el estado activo o inactivo del cliente. |
| `GET` | `/api/v1/organizations/{organizationId}/clients` | Consulta los clientes pertenecientes a una organización. |
| `GET` | `/api/v1/locations` | Lista las ubicaciones disponibles para entregas. |
| `POST` | `/api/v1/locations` | Registra una ubicación asociada a un cliente. |
| `PUT` | `/api/v1/locations/{locationId}` | Actualiza una ubicación de entrega. |
| `PATCH` | `/api/v1/locations/{locationId}/status` | Cambia el estado activo o inactivo de una ubicación. |

##### Planning

Este bounded context administra borradores, rutas publicadas y su ciclo operativo.

| Método | Endpoint | Función |
|---|---|---|
| `POST` | `/api/v1/route-drafts` | Crea una ruta en estado borrador. |
| `GET` | `/api/v1/route-drafts` | Lista los borradores por fecha de ejecución. |
| `GET` | `/api/v1/route-drafts/{routeDraftId}` | Obtiene el detalle de una ruta en borrador. |
| `PUT` | `/api/v1/route-drafts/{routeDraftId}` | Actualiza un borrador antes de su publicación. |
| `PATCH` | `/api/v1/route-drafts/{routeDraftId}/status` | Cambia el estado del borrador, como su publicación. |
| `DELETE` | `/api/v1/route-drafts/{routeDraftId}` | Elimina un borrador si todavía permite cambios. |
| `GET` | `/api/v1/organizations/{organizationId}/route-drafts` | Lista los borradores pertenecientes a una organización. |
| `GET` | `/api/v1/routes` | Lista las rutas públicas por fecha de ejecución. |
| `GET` | `/api/v1/routes/{routeId}` | Obtiene el detalle de una ruta publicada. |
| `GET` | `/api/v1/organizations/{organizationId}/routes` | Lista las rutas visibles para la organización; conductores y ayudantes solo ven las asignadas. |
| `POST` | `/api/v1/routes/{routeId}/load-confirmation` | Confirma la carga de una ruta publicada. |
| `POST` | `/api/v1/routes/{routeId}/dispatch` | Despacha una ruta luego de confirmar los datos operativos. |
| `POST` | `/api/v1/routes/{routeId}/start` | Inicia una ruta asignada al conductor autenticado. |
| `POST` | `/api/v1/routes/{routeId}/deliveries/{deliveryId}/result` | Registra el resultado de una entrega realizada, fallida o parcialmente atendida. |
| `POST` | `/api/v1/routes/{routeId}/complete` | Cierra una ruta, validando que exista una resolución cuando quedan pendientes. |

Las incidencias no tienen actualmente endpoints REST. El módulo móvil del Sprint 3 las almacena de forma segura en el dispositivo mediante `flutter_secure_storage`, separadas por organización y asociadas a los viajes visibles por el usuario.

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

##### Despliegue del backend

El backend ASP.NET Core fue desplegado en Render y configurado para conectarse a una base de datos MySQL remota.

Antes del despliegue se realizaron las siguientes actividades:

- Configuración de una cadena de conexión disponible para el hosting.
- Eliminación de los valores predeterminados de conexión y token del código fuente.
- Configuración de variables de entorno para secretos de producción.
- Compilación del proyecto ASP.NET Core.
- Conexión del backend desplegado con la base de datos MySQL.
- Verificación de los endpoints mediante Swagger y solicitudes autenticadas.
- Uso de HTTPS para las comunicaciones públicas.

Evidencias por incluir:

- URL del backend desplegado.
  https://rutana-api.onrender.com/swagger/index.html

- Captura del servicio activo en Render.

![alt text](assets/images/cap4/api_render.png)

- Captura de Swagger.

![backend-deploy-evidence.png](assets/images/cap4/backend-deploy-evidence.png)

---

- Captura de una solicitud exitosa a un endpoint protegido.

![backend-evidence-2.png](assets/images/cap4/backend-evidence-2.png)

---

![backend-evidence-3.png](assets/images/cap4/backend-evidence-3.png)

---

- Captura de una solicitud no autorizada realizada sin token.

![backend-evidence-1.png](assets/images/cap4/backend-evidence-1.png)

---
##### Despliegue de la aplicación móvil

La aplicación Flutter fue configurada para comunicarse con la URL pública del backend mediante `API_BASE_URL`.

El proceso de despliegue o distribución realizado incluyó:

- Integración de `http` y `flutter_secure_storage`.
- Eliminación de SQLite y `path` como dependencias locales obsoletas.
- Configuración de Android y Gradle.
- Compilación de un APK de depuración.
- Prueba de inicio de sesión contra el backend desplegado.
- Validación del almacenamiento seguro del token.

Evidencias:

- URL o dirección utilizada por Flutter para conectarse al backend.

URL: https://rutana-api.onrender.com/swagger/index.html

- Captura de la aplicación iniciando sesión.

![alt text](assets/images/cap4/login_app.png)


- Captura de cierre de sesión y eliminación del token de sesión.

![alt text](assets/images/cap4/logout_app.png)

- Captura de una cuenta con acceso restringido o sin permisos.

![alt text](assets/images/cap4/restiction_app.png)

### Estado final del Sprint 3

Al finalizar el Sprint 3, el equipo logró integrar los módulos principales del frontend con el backend REST, desplegar el backend con una base de datos remota y preparar el cliente móvil para consumir el servicio. Las principales pendientes técnicas quedan relacionadas con completar todas las pruebas asincrónicas antiguas, habilitar la persistencia remota de incidencias y verificar los flujos finales en el entorno de producción.

**Nota:** Las imágenes, enlaces, URLs, IDs completos y nombres exactos de ramas pueden reemplazarse en las tablas cuando se consolide la evidencia visual del despliegue.

#### 4.2.3.9. Team Collaboration Insights during Sprint

Durante el Sprint 3, el equipo trabajó en paralelo sobre dos repositorios: Rutana-App-Mobile-Flutter y Rutana-Backend. Se mantuvo la matriz LACX: cada líder se responsabilizó de su bounded context (IAM, Suscriptions, Fleet, CRM y Planning) tanto en el backend como en la integración con la aplicación móvil, y el resto de integrantes participó como colaborador.

Las principales prácticas de colaboración fueron:

Desarrollo en ramas feature/* y fix/* (por ejemplo, fix/planning), integradas en develop y luego en main para el despliegue.
Commits con Conventional Commits y alcance por módulo (feat(iam), feat(planning), feat(fleet), refactor(routes), test(profile)).
Coordinación entre los equipos de backend y móvil para alinear contratos de la API (endpoints, DTOs e identificadores de rutas, equipos y entregas).
Reuniones de seguimiento en Discord para revisar avances, resolver conflictos de integración y validar el despliegue en Render.


Aplicación móvil

Analíticos de colaboración

![alt text](assets/images/cap4/Analytics_Colaborations_App_Flutter_3.png)

Analíticos de commits de GitHub

![alt text](assets/images/cap4/Analytics_Commitss_App_Flutter_3.png)

Web Services

Analíticos de colaboración

![alt text](assets/images/cap4/Analytics_Colaborations_Backend_3.png)

Analíticos de commits de GitHub

![alt text](assets/images/cap4/Analytics_Commits_Backend_3.png)



[1]: https://trello.com "Trello"
[2]: https://cucumber.io/docs/gherkin/ "Guía Gherkin"
[3]: https://figma.com "Figma"
[4]: https://code.visualstudio.com "VS Code"
[5]: https://git-scm.com "Git"
[6]: https://pages.github.com "GitHub Pages"
[7]: https://miro.com "Miro"
[8]: https://plantuml.com "PlantUML"

[kotlin-android]: https://developer.android.com/kotlin/style-guide
[kotlin]: https://kotlinlang.org/docs/coding-conventions.html
[compose]: https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md
[material]: https://m3.material.io/
[android-arch]: https://developer.android.com/topic/architecture
[app-quality]: https://developer.android.com/docs/quality-guidelines/core-app-quality
[sqlite]: https://www.sqlite.org/lang.html
[room]: https://developer.android.com/training/data-storage/room
[retrofit]: https://square.github.io/retrofit/
[coil]: https://coil-kt.github.io/coil/compose/
[gherkin]: https://cucumber.io/docs/gherkin/reference/

