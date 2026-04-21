# Presto Web API – Postman Collection

Colección de **Postman** con ejemplos de uso de la **Presto Web API**.
Incluye peticiones organizadas por escenarios que permiten probar fácilmente las funcionalidades principales de la API, como autenticación, navegación de carpetas y archivos, y operaciones sobre proyectos y bases de datos.

Esta colección está pensada como **guía práctica y punto de partida** para desarrolladores que necesiten integrar o probar la API desde herramientas como Postman.

---

# 📦 Contenido

La colección incluye varios flujos de ejemplo que muestran cómo interactuar con la API.

## 1. Comunicación básica

Flujo básico de interacción con el servidor.

Operaciones incluidas:

* **Login** – Autenticación de usuario en el servidor.
* **GetServerInfo** – Obtiene información del servidor.
* **IsAlive** – Verifica que la sesión sigue activa.
* **Logout** – Cierre de sesión.

Este flujo permite comprobar rápidamente que la API está accesible y funcionando.

---

## 2. Listado de carpetas

Ejemplo de navegación por la estructura de carpetas del servidor.

Operaciones:

* Login
* **ListFolders**
* Logout

---

## 3. Listado de archivos

Ejemplo de cómo obtener los archivos dentro de una carpeta.

Operaciones:

* Login
* **ListFiles**
* **CheckContinue** (para operaciones asíncronas)
* Logout

---

## 4. Operaciones sobre base de datos

Ejemplo de modificación de datos dentro de un proyecto.

Operaciones:

* Login
* **OpenProject**
* **CheckContinue**
* **InsertRecord** en una tabla

Este flujo muestra cómo abrir un proyecto y realizar operaciones de inserción de datos.

---

# ⚙️ Variables de entorno

La colección utiliza variables para facilitar su configuración.

| Variable          | Descripción                                    |
| ----------------- | ---------------------------------------------- |
| `base_url`        | URL base de la API                             |
| `user`            | Usuario de autenticación                       |
| `password`        | Contraseña del usuario                         |
| `server_instance` | Identificador de la instancia del servidor     |
| `session_guid`    | Identificador de sesión generado tras el login |
| `project_path`    | Ruta del proyecto que se va a abrir            |

Estas variables pueden configurarse en **Postman Environment** o directamente dentro de la colección.

---

# 🚀 Uso

## 1. Importar la colección

1. Abrir **Postman**
2. Seleccionar **Import**
3. Cargar el archivo:

```
Uso de PrestoWebApi.postman_collection.json
```

---

## 2. Configurar variables

Configurar las variables necesarias:

```
base_url
user
password
server_instance
project_path
```

---

## 3. Ejecutar las peticiones

Puedes ejecutar:

* peticiones individuales
* carpetas completas
* o toda la colección

Los tests incluidos gestionan automáticamente valores como:

* `session_guid`
* resultados de operaciones asíncronas

---

# 🧪 Tests incluidos

La colección incluye scripts de test en Postman para:

* validar respuestas del servidor
* guardar automáticamente valores necesarios para las siguientes peticiones
* gestionar operaciones asíncronas mediante **CheckContinue**

Esto permite ejecutar flujos completos de forma automática.

---

# 📂 Estructura de la colección

```
Presto Web API
│
├── Comunicación básica
│   ├── Login
│   ├── GetServerInfo
│   ├── IsAlive
│   └── Logout
│
├── Listado de carpetas
│   ├── Login
│   ├── ListFolders
│   └── Logout
│
├── Listado de archivos
│   ├── Login
│   ├── ListFiles
│   ├── CheckContinue
│   └── Logout
│
└── Operaciones sobre base de datos
    ├── Login
    ├── OpenProject
    ├── CheckContinue
    └── InsertRecord
```

---

# 👨‍💻 Requisitos

* Postman
* Acceso a un servidor con **Presto Web API**
* Credenciales válidas

---

# 📄 Licencia

Este repositorio se proporciona como ejemplo de uso de la API.
Puedes adaptarlo y reutilizarlo según tus necesidades.
