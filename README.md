# Gestor de Incidencias Municipales

Sistema web desarrollado con **Django** y **PostgreSQL** para la gestión integral de incidencias municipales, encuestas territoriales, evidencias multimedia y estructura organizacional (direcciones, departamentos y cuadrillas de trabajo).

---

## Tabla de Contenidos

- [Características Principales](#-características-principales)
- [Stack Tecnológico](#-stack-tecnológico)
- [Arquitectura del Proyecto](#-arquitectura-del-proyecto)
- [Roles y Permisos](#-roles-y-permisos)
- [Ciclo de Vida de Incidencias y Multimedia](#-ciclo-de-vida-de-incidencias-y-multimedia)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación y Puesta en Marcha](#-instalación-y-puesta-en-marcha)
- [Variables de Entorno y Configuración](#-variables-de-entorno-y-configuración)
- [Rutas Principales](#-rutas-principales)

---

## Características Principales

- **Autenticación y Perfiles (`registration/`, `personas/`)**:
  - Inicio y cierre de sesión, registro de usuarios, recuperación/cambio de contraseña y edición de perfil y correo electrónico.
  - Creación automática de perfil (`Profile`) al registrar usuarios y redirección inteligente al dashboard correspondiente según su rol (`check_profile`).
- **Dashboards por Rol (`personas/`)**:
  - Vistas dedicadas para **Administrador**, **Dirección**, **Departamento**, **Jefe de Cuadrilla** y **Territorial**, con métricas y accesos rápidos acordes a cada perfil.
- **Gestión Organizacional (`organizacion/`)**:
  - Administración (CRUD, detalle y activación/desactivación) de **Direcciones** y **Departamentos**.
  - Asignación de cuadrillas (`JefeCuadrilla`) a departamentos y encargados.
  - Endpoints de API REST mediante Django REST Framework para consulta de direcciones, encargados y gestión de departamentos.
- **Gestión y Clasificación de Incidencias (`incidencias/`)**:
  - Registro, edición, consulta de detalle, eliminación y finalización de incidencias geolocalizadas (`latitud`, `longitud`) con datos de contacto del vecino.
  - Administración de **Tipos de Incidencia** (`TipoIncidencia` con niveles de gravedad Alta/Media/Baja) y **Preguntas Base** (`PreguntaBase`).
  - Adjunto de evidencias multimedia y consulta dinámica de cuadrillas por departamento.
- **Gestión Territorial y Encuestas (`territorial_app/`)**:
  - Validación, rechazo (con motivo), reasignación y finalización de incidencias desde el rol territorial.
  - Creación, edición, activación/desactivación y respuesta de **Encuestas** asociadas a departamentos, tipos de incidencia e incidencias, incluyendo carga y eliminación de evidencias.

---

## Stack Tecnológico

- **Backend**: Python, Django `5.2.4`, Django REST Framework (`rest_framework`, `rest_framework.authtoken`)
- **Base de Datos**: PostgreSQL (`psycopg2-binary==2.9.10`)
- **Frontend**: Django Templates, Bootstrap `5.3.3`, Bootstrap Icons `1.11.0`, `django-widget-tweaks==1.5.0`
- **Localización**: Español Chile (`es-cl`), zona horaria `America/Santiago`

---

## Arquitectura del Proyecto

```text
Gestor-de-Incidencias-Municipales/
├── encuestas/               # Configuración principal del proyecto (settings, urls, wsgi, asgi)
├── core/                    # Modelos centrales, utilidades de permisos y comando init_roles
├── personas/                # Dashboards por rol, check_profile y gestión de usuarios
├── organizacion/            # Direcciones, departamentos, cuadrillas y API REST (ViewSets)
├── incidencias/             # Ciclo de incidencias, tipos de incidencia y preguntas base
├── territorial_app/         # Validación/rechazo/reasignación territorial y módulo de encuestas
├── registration/            # Login, registro, perfiles de usuario y recuperación de cuenta
├── encuestas_app/           # Aplicación auxiliar registrada en el proyecto
├── templates/               # Plantillas HTML globales (base.html, main_base.html y por módulo)
├── static/                  # Recursos estáticos
├── manage.py
└── requirements.txt
```

---

## Roles y Permisos

El proyecto incluye el comando de gestión `init_roles` (`core/management/commands/init_roles.py`) para inicializar los grupos base del sistema:

| Grupo | Descripción general |
| :--- | :--- |
| `Administrador` | Acceso global al panel de administración, gestión de usuarios, direcciones, departamentos e incidencias. |
| `dirección` | Supervisión a nivel de Dirección municipal y sus departamentos asociados. |
| `depto` | Gestión operativa a nivel de Departamento y asignación de cuadrillas. |
| `jefe_cuadrilla` | Atención y seguimiento de incidencias asignadas a su cuadrilla (Pendiente, En Progreso, Completada). |
| `territorial` | Gestión de encuestas en terreno y validación, rechazo o reasignación de incidencias. |

---

## Ciclo de Vida de Incidencias y Multimedia

- **Estados de `Incidencia`**: `Pendiente`, `En Progreso`, `Completada`, `Rechazada` y `Validada`.
- **Evidencias (`Multimedia`)**: Almacenadas en `media/evidencias/%Y/%m/%d/` con un límite máximo de carga configurado en `300 MB` (`MAX_UPLOAD_SIZE`). Formatos admitidos:
  - **Imágenes**: `jpg`, `jpeg`, `png`, `gif`, `webp`
  - **Videos**: `mp4`, `mpeg`, `avi`, `mov`
  - **Audio**: `mp3`, `wav`, `ogg`, `m4a`
  - **Documentos**: `pdf`, `doc`, `docx`, `txt`

---

## Requisitos Previos

- **Python** 3.11+
- **PostgreSQL** en ejecución (puerto por defecto `5432`)
- **pip** (o gestor de entornos como `venv` / `conda`)

---

## Instalación y Puesta en Marcha

1. **Clonar el repositorio y acceder al directorio del proyecto**:
   ```bash
   git clone <url-del-repositorio>
   cd Gestor-de-Incidencias-Municipales
   ```

2. **Crear y activar un entorno virtual**:
   ```bash
   python -m venv venv
   # Windows (PowerShell)
   .\venv\Scripts\Activate.ps1
   # Linux / macOS
   source venv/bin/activate
   ```

3. **Instalar dependencias**:
   ```bash
   pip install -r requirements.txt
   ```
   > **Nota**: `encuestas/settings.py` declara `rest_framework` y `rest_framework.authtoken` en `INSTALLED_APPS`. Si no está instalado en tu entorno, instala `djangorestframework` con `pip install djangorestframework`.

4. **Configurar la base de datos PostgreSQL**:
   Asegúrate de tener creada la base de datos configurada en `encuestas/settings.py` (por defecto `NAME: "prueba"`, `USER: "postgres"`, `HOST: "localhost"`, `PORT: "5432"`) o ajusta las credenciales según tu entorno local.

5. **Ejecutar migraciones e inicializar roles**:
   ```bash
   python manage.py migrate
   python manage.py init_roles
   ```

6. **Crear un superusuario**:
   ```bash
   python manage.py createsuperuser
   ```

7. **Iniciar el servidor de desarrollo**:
   ```bash
   python manage.py runserver
   ```
   Accede desde el navegador a `http://127.0.0.1:8000/`.

---

## Variables de Entorno y Configuración

`encuestas/settings.py` lee las siguientes variables de entorno (con valores por defecto para desarrollo local):

| Variable | Descripción | Valor por defecto |
| :--- | :--- | :--- |
| `DJANGO_SECRET_KEY` | Clave secreta de Django | `"cambia-esta-clave-en-produccion"` |
| `DJANGO_DEBUG` | Modo depuración (`"True"` / `"False"`) | `"True"` |
| `DJANGO_ALLOWED_HOSTS` | Hosts permitidos separados por coma | `"localhost,127.0.0.1"` |

Para correos en desarrollo, `EMAIL_BACKEND` está configurado por defecto con `django.core.mail.backends.console.EmailBackend`.

---

## Rutas Principales

| Prefijo URL | Módulo | Propósito |
| :--- | :--- | :--- |
| `/` | Redirección | Redirige a `personas:check_profile` según el rol autenticado |
| `/accounts/` | `django.contrib.auth` | Rutas estándar de autenticación y recuperación de contraseña |
| `/registration/` | `registration` | Login, logout, registro y edición de perfil |
| `/personas/` | `personas` | Dashboards por rol y administración de usuarios |
| `/core/` | `core` | Vistas administrativas y gestión de usuarios |
| `/organizacion/` | `organizacion` | Direcciones, departamentos y asignación de cuadrillas |
| `/incidencias/` | `incidencias` | Incidencias, tipos de problema, preguntas base y evidencias |
| `/territorial/` | `territorial_app` | Validación territorial y gestión de encuestas |
| `/admin/` | `django.contrib.admin` | Panel administrativo nativo de Django |
