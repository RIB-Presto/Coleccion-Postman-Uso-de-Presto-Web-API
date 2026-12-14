# Web API de Presto – Colección de Postman

Colección de **Postman** con ejemplos de uso del **Web API de Presto**.
Incluye peticiones organizadas por escenarios que permiten probar fácilmente las funcionalidades principales de la API, como autenticación, navegación de carpetas y archivos, y operaciones sobre obras y bases de datos.

Esta colección está pensada como **guía práctica y punto de partida** para desarrolladores que necesiten integrar o probar la API desde herramientas como Postman.

Si prefieres trabajar en C#, consulta [PrestoCloud-client-base](https://github.com/RIB-Presto/PrestoCloud-client-base) y los ejemplos que se basan en él.

---

# Contenido

Cada carpeta es un **flujo completo e independiente** (Login → operaciones → Logout) que puede ejecutarse por separado.

## 1. Comunicación básica

Flujo básico de interacción con el servidor. Permite comprobar rápidamente que la API está accesible y funcionando.

* **Login** – Autenticación de usuario en el servidor.
* **GetServerInfo** – Obtiene información del servidor.
* **IsAlive** – Verifica que la sesión sigue activa.
* **Logout** – Cierre de sesión.

---

## 2. Listado de carpetas

Ejemplo de navegación por la estructura de carpetas del servidor.

* Login
* **ListFolders** – Lista las subcarpetas de la raíz (para otra carpeta, cambiar `path` en el cuerpo de la petición).
* Logout

---

## 3. Listado de archivos

Ejemplo de cómo obtener los archivos dentro de una carpeta.

* Login
* **ListFiles** – Lista los archivos de la carpeta indicada en `path`.
* **CheckListFiles** – Consulta el resultado mediante `CheckContinue` si la operación es asíncrona.
* Logout

---

## 4. Operaciones sobre base de datos

Ejemplo de modificación de datos dentro de una obra.

* Login
* **OpenProject** – Abre la obra indicada en `project_path`.
* **CheckOpenProject** – Espera a que la obra esté abierta mediante `CheckContinue`.
* **InsertRecord** – Inserta **1.000 conceptos** de ejemplo en la tabla `Conceptos` (`Code 0` … `Code 999`, naturaleza 5 = partida) en una sola llamada.
* **CloseProject** – Cierra la obra.
* Logout

> **Importante:** este flujo **modifica la obra**. Utiliza siempre una obra de pruebas.

---

# Operaciones asíncronas y códigos de retorno

Todas las respuestas incluyen un campo `retCode`:

| `retCode` | Significado                                                       |
| --------- | ----------------------------------------------------------------- |
| `0`       | Operación completada correctamente.                               |
| `10`      | Operación **asíncrona** en curso: todavía no hay resultado.       |
| Otro      | Error. Consultar el resto de la respuesta.                        |

## Qué hacer cuando se recibe `retCode` 10

La operación sigue ejecutándose en el servidor. Hay que guardar el `requestGuid` de la respuesta y **llamar a `CheckContinue` con ese `requestGuid`, repetidamente, hasta que devuelva un valor distinto de `10`**:

* `retCode` **10** → sigue en curso: esperar un momento y volver a llamar a `CheckContinue`.
* `retCode` **0** → la operación ha terminado **correctamente**. La respuesta de `CheckContinue` contiene el resultado (por ejemplo, la lista de archivos o el `projectGuid`).
* **Cualquier otro valor** → la operación ha terminado **con error**. Dejar de consultar y revisar la respuesta.

```
Operación ──► retCode 0  ──► Correcto, resultado en la respuesta
          └─► retCode 10 ──► CheckContinue ──► retCode 10 ──► esperar y repetir CheckContinue
                                           ├─► retCode 0  ──► Correcto, resultado en la respuesta
                                           └─► otro valor ──► Error
```

La colección gestiona esto automáticamente:

* Si la operación responde de forma **síncrona** (`0`), la petición `Check…` se omite.
* Si responde de forma **asíncrona** (`10`), la petición `Check…` se repite cada 300 ms mientras devuelva `10`, con un máximo de 20 intentos. El test marca la petición como correcta si termina en `0` y como fallida si termina con cualquier otro valor o se agotan los intentos.

---

# Variables

Las variables están definidas en la propia colección (pestaña **Variables**).

**A rellenar por el usuario:**

| Variable          | Descripción                                                     |
| ----------------- | --------------------------------------------------------------- |
| `base_url`        | URL base de la API                                              |
| `user`            | Usuario de autenticación                                        |
| `password`        | Contraseña del usuario                                          |
| `server_instance` | Identificador de la instancia del servidor                      |
| `project_path`    | Ruta de la obra que se abre en la carpeta 4                     |

**Automáticas** (las rellenan los scripts de la colección):

| Variable        | Descripción                                           |
| --------------- | ----------------------------------------------------- |
| `session_guid`  | Identificador de sesión generado tras el Login        |
| `request_guid`  | Identificador de la operación asíncrona pendiente     |
| `check_retries` | Reintentos restantes de `CheckContinue`               |
| `project_guid`  | Identificador de la obra abierta                      |

> **Consejo:** para no guardar la contraseña dentro de la colección, puedes crear un **Environment** de Postman con las mismas variables; los valores del Environment tienen prioridad.

---

# Uso

## 1. Importar la colección

1. Abrir **Postman**
2. Seleccionar **Import**
3. Cargar el archivo:

```
Uso de PrestoWebApi.postman_collection.json
```

## 2. Configurar variables

Rellenar `base_url`, `user`, `password`, `server_instance` y, si se va a usar la carpeta 4, `project_path`.

## 3. Ejecutar las peticiones

* Para ejecutar un flujo completo, usar **Run folder** (Collection Runner) sobre una carpeta. Es la forma recomendada, porque los reintentos de `CheckContinue` solo funcionan en el Runner.
* También se pueden lanzar las peticiones una a una, en orden, con **Send**.

Cada petición incluye una descripción con lo que hace y qué datos usa.

---

# Tests incluidos

Los scripts de la colección:

* validan que cada respuesta es correcta (`retCode`)
* guardan automáticamente `session_guid`, `request_guid` y `project_guid`
* gestionan las operaciones asíncronas mediante **CheckContinue**
* muestran en la consola de Postman los resultados relevantes

---

# Estructura de la colección

```
Uso de PrestoWebApi
│
├── 1. Comunicación básica
│   ├── Login
│   ├── GetServerInfo
│   ├── IsAlive
│   └── Logout
│
├── 2. Listado de carpetas
│   ├── Login
│   ├── ListFolders
│   └── Logout
│
├── 3. Listado de archivos
│   ├── Login
│   ├── ListFiles
│   ├── CheckListFiles
│   └── Logout
│
└── 4. Operaciones sobre base de datos
    ├── Login
    ├── OpenProject
    ├── CheckOpenProject
    ├── InsertRecord
    ├── CloseProject
    └── Logout
```

---

# Requisitos

* Postman
* Acceso a un servidor con el **Web API de Presto**
* Credenciales válidas
* Para la carpeta 4, una obra de pruebas en el servidor

---

# Licencia

Publicado bajo **The Unlicense** (dominio público).
Puedes adaptarlo y reutilizarlo según tus necesidades.
