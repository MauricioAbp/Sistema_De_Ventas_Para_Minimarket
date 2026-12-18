# Sistema de ventas para minimarket

Aplicación web Full Stack para la gestión de las operaciones de un minimarket. Integra un backend desarrollado con Java y Spring Boot, un frontend construido con Angular y una base de datos MySQL.

El sistema reúne en una sola plataforma las funciones de punto de venta, control de caja, inventario y administración del negocio.

## Descargar el proyecto

Puedes obtener el código fuente de dos maneras:

- **[Descargar proyecto en ZIP](https://github.com/MauricioAbp/Sistema_De_Ventas_Para_Minimarket/archive/refs/heads/agents/funciones-del-chatbot.zip)**: descarga el repositorio completo sin necesidad de Git.
- **Clonar con Git**:

```bash
git clone https://github.com/MauricioAbp/Sistema_De_Ventas_Para_Minimarket.git
cd Sistema_De_Ventas_Para_Minimarket
```

## Funcionalidades

- Autenticación de usuarios y autorización por roles (administrador y cajero).
- Verificación de identidad mediante MFA.
- Panel principal con indicadores del negocio.
- Administración de productos y categorías.
- Gestión de proveedores y compras.
- Registro de ventas desde el punto de venta (POS).
- Apertura y cierre de caja.
- Descuento de stock y registro de movimientos de inventario.
- Consulta de reportes de ventas.
- Generación de boletas imprimibles.

## Tecnologías

| Componente | Tecnologías |
|---|---|
| Backend | Java 17, Spring Boot 4, Spring Security, Spring Data JPA |
| Frontend | Angular 21, TypeScript, HTML, CSS |
| Base de datos | MySQL |
| Autenticación | Spring Security, JWT y MFA/TOTP |
| Construcción | Maven y npm |
| Despliegue | Docker y Render |

## Arquitectura

El proyecto está organizado en dos módulos principales:

```text
Sistema_De_Ventas_Para_Minimarket/
├── backend/
│   ├── src/main/java/       # API REST, controladores, servicios y persistencia
│   └── pom.xml              # Dependencias y configuración Maven
├── frontend/
│   ├── src/app/             # Vistas, componentes, rutas y servicios Angular
│   └── package.json         # Dependencias y scripts npm
├── Dockerfile               # Construcción de frontend y backend
├── render.yaml              # Configuración de despliegue en Render
├── RENDER_DEPLOY.md         # Guía de despliegue
└── README.md
```

El backend expone los servicios REST y gestiona las reglas de negocio y el acceso a datos. Angular consume esos servicios mediante clientes HTTP. En el despliegue Docker, Angular se compila y sus archivos estáticos se incorporan al paquete de Spring Boot, por lo que ambos se sirven desde el mismo dominio.

## Requisitos para ejecutar localmente

- Java 17.
- Maven 3.9 o superior (o Maven Wrapper, si se incorpora al entorno).
- Node.js 22 o compatible con Angular CLI 21.
- npm 11.
- MySQL 8 o una instancia compatible.

## Configuración y ejecución

### 1. Preparar la base de datos

Crea una base de datos MySQL llamada `minimarket`:

```sql
CREATE DATABASE minimarket;
```

### 2. Configurar el backend

Abre una terminal en la carpeta `backend` y define las variables de entorno. Ajusta los valores según tu instalación:

**Windows PowerShell**
```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/minimarket"
$env:DB_USERNAME="root"
$env:DB_PASSWORD="tu_contrasena"
$env:JWT_SECRET="reemplaza_por_una_clave_aleatoria_larga"
$env:ADMIN_USERNAME="admin"
$env:ADMIN_PASSWORD="define_una_contrasena_segura"
```

**Linux o macOS**
```bash
export DB_URL="jdbc:mysql://localhost:3306/minimarket"
export DB_USERNAME="root"
export DB_PASSWORD="tu_contrasena"
export JWT_SECRET="reemplaza_por_una_clave_aleatoria_larga"
export ADMIN_USERNAME="admin"
export ADMIN_PASSWORD="define_una_contrasena_segura"
```

Inicia el backend desde la carpeta `backend`:

```bash
mvn spring-boot:run
```

La API estará disponible en `http://localhost:8080`.

### 3. Configurar el frontend

En otra terminal, desde la carpeta `frontend`, instala las dependencias e inicia Angular:

```bash
npm ci
npm start
```

Abre `http://localhost:4200` en el navegador. El servidor de desarrollo utiliza la configuración de proxy del frontend para comunicarse con el backend local.

### 4. Acceso inicial

Utiliza el nombre de usuario y la contraseña definidos mediante `ADMIN_USERNAME` y `ADMIN_PASSWORD` para el usuario administrador inicial. Si la cuenta requiere verificación MFA, completa el proceso de configuración y validación que presenta la aplicación.

> No publiques credenciales, claves JWT ni archivos con variables de entorno. Usa valores propios en tu entorno local.

## Ejecutar con Docker

El repositorio incluye un `Dockerfile` multi-stage que compila Angular y Spring Boot y genera una imagen de ejecución. La aplicación requiere que se configuren las variables de conexión a la base de datos, las credenciales del administrador y `JWT_SECRET`.

Para desplegar en Render mediante el archivo Blueprint, consulta [RENDER_DEPLOY.md](RENDER_DEPLOY.md). La guía describe la configuración de la base de datos externa y las variables requeridas.

## Autor

**Mauricio Barriga Pozo**  
Estudiante de Ingeniería de Sistemas.

## Propósito

Proyecto desarrollado para aplicar conocimientos de ingeniería de software y desarrollo Full Stack, integrando una interfaz web, servicios REST, autenticación, persistencia relacional y procesos habituales de un punto de venta.
