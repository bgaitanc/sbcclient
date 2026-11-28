# Manual de Usuario — Sistema Básico de Contabilidad (`sbcclient`)

> **Aplicación**: Sistema Básico de Contabilidad (SBC) — Cliente Web (`sbcclient`)
> **Alcance**: Guía operativa completa para usuarios finales y administradores del sistema frontend web.
> **Idioma de la interfaz**: Español

---

## Tabla de Contenidos

1. [Introducción y Visión General](#1-introducción-y-visión-general)
2. [Requisitos de Acceso e Inicio de Sesión](#2-requisitos-de-acceso-e-inicio-de-sesión)
3. [Navegación e Interfaz General](#3-navegación-e-interfaz-general)
4. [Módulo 1: Dashboard Financiero](#4-módulo-1-dashboard-financiero)
5. [Módulo 2: Catálogo de Cuentas (Plan de Cuentas)](#5-módulo-2-catálogo-de-cuentas-plan-de-cuentas)
6. [Módulo 3: Asientos Contables](#6-módulo-3-asientos-contables)
7. [Módulo 4: Carga Masiva de Asientos](#7-módulo-4-carga-masiva-de-asientos)
8. [Módulo 5: Estados Financieros](#8-módulo-5-estados-financieros)
9. [Módulo 6: Periodos Contables](#9-módulo-6-periodos-contables)
10. [Módulo 7: Logs del Sistema](#10-módulo-7-logs-del-sistema)
11. [Módulo 8: Gestión de Usuarios](#11-módulo-8-gestión-de-usuarios)
12. [Preguntas Frecuentes y Solución de Problemas](#12-preguntas-frecuentes-y-solución-de-problemas)
13. [Glosario](#13-glosario)

---

## 1. Introducción y Visión General

El **Sistema Básico de Contabilidad (SBC)** es una aplicación web diseñada para centralizar la operación contable y financiera de una organización. Desde una interfaz moderna con soporte para modo oscuro y claro, permite estructurar el catálogo contable, registrar partidas individuales o masivas, controlar periodos mensuales, emitir estados financieros descargables, auditar transacciones y administrar usuarios.

### Resumen de módulos del sistema

| Módulo                  | Ruta              | Finalidad principal                                                                                 |
| :---------------------- | :---------------- | :-------------------------------------------------------------------------------------------------- |
| **Iniciar Sesión**      | `/login`          | Autenticación de usuarios mediante credenciales y gestión automática de sesión.                     |
| **Dashboard**           | `/`               | Resumen ejecutivo de saldos globales, resultados, movimientos recientes y cuentas más activas.      |
| **Catálogo de Cuentas** | `/accounts`       | Gestión jerárquica en árbol del Plan de Cuentas (cuentas raíz, subcuentas, edición y eliminación).  |
| **Asientos Contables**  | `/journalEntries` | Registro, consulta expandible, edición y eliminación de asientos con validación de partida doble.   |
| **Carga Masiva**        | `/batch`          | Descarga de plantilla Excel, importación masiva de asientos e historial paginado de cargas.         |
| **Estados Financieros** | `/reports`        | Emisión en pantalla y exportación a Excel/PDF del Balance General y del Estado de Resultados.       |
| **Periodos Contables**  | `/periods`        | Apertura y cierre contable mensual con selección de cuenta de patrimonio para el asiento de cierre. |
| **Logs del Sistema**    | `/logs`           | Consulta filtrable y paginada de la bitácora de auditoría de transacciones.                         |
| **Usuarios**            | `/users`          | Alta, búsqueda, edición de perfil, asignación de roles y cambio de contraseña de usuarios.          |

### Flujo operativo recomendado

```mermaid
flowchart TD
  A["1. Iniciar Sesión<br/>/login"] --> B["2. Estructurar Plan de Cuentas<br/>/accounts"]
  B --> C["3. Abrir Periodo Contable<br/>/periods"]
  C --> D{"4. Registrar Movimientos"}
  D -->|Individual| E["Asientos Contables<br/>/journalEntries"]
  D -->|Masivo Excel| F["Carga Masiva<br/>/batch"]
  E --> G["5. Monitorear Dashboard<br/>/"]
  F --> G
  G --> H["6. Emitir y Exportar<br/>Estados Financieros /reports"]
  H --> I["7. Cerrar Periodo Contable<br/>/periods"]
  I --> J["8. Auditar Actividad<br/>Logs /logs"]
```

---

## 2. Requisitos de Acceso e Inicio de Sesión

### Requisitos previos del navegador

Para operar la aplicación correctamente se requiere:

- Un navegador web moderno actualizado (Google Chrome, Microsoft Edge, Mozilla Firefox o Safari).
- **JavaScript** y **Almacenamiento Local (`localStorage`)** habilitados (necesarios para conservar la sesión activa y la preferencia de tema claro/oscuro).
- Credenciales activas (`Usuario` y `Contraseña`) asignadas por un administrador del sistema.

### Cómo iniciar sesión

1. Abra la URL de la aplicación en su navegador (en entorno local suele ser `http://localhost:5173`).
2. Si no tiene una sesión activa, el sistema lo redirigirá automáticamente a la pantalla **Iniciar Sesión** (`/login`).
3. Complete los campos del formulario:

| Campo          | Obligatorio | Descripción y comportamiento                                                                                                                                            |
| :------------- | :---------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Usuario**    | Sí          | Nombre de usuario registrado. Si queda vacío al salir del campo muestra: _"El nombre del usuario es requerido"_.                                                        |
| **Contraseña** | Sí          | Clave de acceso. Incluye un botón con icono de ojo a la derecha para alternar entre ocultar y mostrar el texto. Si queda vacía muestra: _"La contraseña es requerida"_. |

4. Haga clic en el botón **Entrar** (la pantalla no envía el formulario al pulsar la tecla `Enter`, por lo que debe pulsar el botón explícitamente).
   - Si algún campo queda vacío tras perder el foco o al intentar enviar, el botón **Entrar** se deshabilitará hasta corregir el error; también se deshabilita mientras la solicitud esté en proceso.
   - Si las credenciales son incorrectas, aparecerá un mensaje de error en rojo sobre los campos del formulario.
   - Si la autenticación es exitosa, accederá automáticamente al **Dashboard Financiero** (`/`).

> **Nota**: Si ya inició sesión previamente y navega manualmente a `/login`, la aplicación lo redirigirá de vuelta a la pantalla principal (`/`).

### Ciclo de vida y renovación de sesión

La aplicación administra la sesión de forma transparente mediante tokens almacenados en el navegador:

```mermaid
sequenceDiagram
  actor Usuario
  participant App as sbcclient (Navegador)
  participant API as Servidor API SBC

  Usuario->>App: Ingresa Usuario y Contraseña y pulsa "Entrar"
  App->>API: Solicitud de autenticación
  API-->>App: Token de acceso + Refresh Token + Datos del usuario
  App-->>Usuario: Redirección al Dashboard (/)

  Note over App,API: Durante el uso normal
  App->>API: Petición con token actual
  alt Token vigente
    API-->>App: Respuesta exitosa
  else Token expirado (HTTP 401)
    App->>API: Solicitud automática de renovación de sesión
    alt Renovación exitosa
      API-->>App: Nuevos tokens
      App->>API: Reintento automático de la petición original
      API-->>App: Respuesta exitosa
    else Renovación rechazada
      App-->>Usuario: Cierre automático de sesión y redirección a /login
    end
  end
```

---

## 3. Navegación e Interfaz General

Una vez autenticado, todas las pantallas comparten una estructura consistente compuesta por tres áreas principales:

1. **Barra superior (`Header`)**:
   - **Izquierda**: Logotipo de libro y título **"Sistema básico de contabilidad"**.
   - **Derecha**:
     - **Botón de cambio de tema** (icono de sol o luna, etiqueta accesible _"Cambiar tema"_): alterna entre **Modo Oscuro** (activo por defecto en la primera visita) y **Modo Claro**. La preferencia se recuerda automáticamente en el navegador.
     - **Indicador de usuario**: avatar circular con la inicial de su usuario junto a su nombre de usuario (en pantallas muy estrechas solo se muestra el avatar).
     - **Botón de cerrar sesión** (icono de puerta de salida): cierra la sesión activa, limpia las credenciales locales del navegador y regresa a `/login`.
2. **Menú lateral izquierdo (fijo)**:
   - Muestra los 8 módulos operativos con su icono correspondiente.
   - El módulo actual se resalta con el color primario del tema y texto en negrita.
3. **Área principal de contenido**:
   - Presenta el módulo seleccionado dentro de un contenedor con desplazamiento horizontal automático si una tabla excede el ancho disponible.

### Elementos transversales de retroalimentación

- **Notificaciones emergentes (`Snackbar`)**: Tras guardar, editar, eliminar, cargar archivos o descargar reportes, aparece un aviso en la esquina inferior derecha durante aproximadamente **4 segundos** (verde para éxito, rojo para error). Puede cerrarlo antes haciendo clic en la `X`.
- **Diálogos de confirmación**: Antes de ejecutar acciones irreversibles (como eliminar una cuenta o un asiento), el sistema solicita confirmación explícita mediante una ventana modal con los botones **Cancelar** y **Eliminar**.
- **Formatos numéricos y de fecha**:
  - Las tarjetas del Dashboard muestran montos formateados en **Córdobas Nicaragüenses (`NIO`, formato `es-NI`)**.
  - Las tablas contables y estados financieros muestran cifras con **2 decimales**.
  - Los campos de fecha emplean el selector de calendario nativo del navegador.

---

## 4. Módulo 1: Dashboard Financiero

**Acceso**: Menú lateral → **Dashboard** (`/`).

El Dashboard ofrece una fotografía inmediata del estado financiero de la organización y se actualiza automáticamente tras registrar, modificar o eliminar asientos contables o ejecutar una carga masiva.

### Indicadores clave (Tarjetas de Resumen)

**Primera fila — Posición financiera y resultado:**

| Tarjeta           | Qué representa                                                                                                |
| :---------------- | :------------------------------------------------------------------------------------------------------------ |
| **Total Activos** | Saldo acumulado de todas las cuentas de activo.                                                               |
| **Total Pasivos** | Saldo acumulado de todas las cuentas de pasivo.                                                               |
| **Patrimonio**    | Saldo acumulado de las cuentas de patrimonio.                                                                 |
| **Utilidad Neta** | Resultado neto del ejercicio. Cambia su icono y acento visual según sea positiva (`>= 0`) o negativa (`< 0`). |

**Segunda fila — Resultados operativos:**

| Tarjeta      | Qué representa                          |
| :----------- | :-------------------------------------- |
| **Ingresos** | Total acumulado de cuentas de ingresos. |
| **Costos**   | Total acumulado de cuentas de costos.   |
| **Gastos**   | Total acumulado de cuentas de gastos.   |

### Tablas de seguimiento

Debajo de las tarjetas se presentan dos tablas de consulta rápida:

1. **Movimientos Recientes**:
   - **Columnas**: `Código`, `Fecha`, `Descripción`, `Monto`.
   - Muestra los asientos registrados más recientemente. Si no hay datos, indica _"No hay movimientos recientes"_.
2. **Cuentas con Mayor Actividad**:
   - **Columnas**: `Cuenta` (nombre y código contable debajo), `Mov.` (número de movimientos), `Total` (monto acumulado).
   - Permite identificar rápidamente las cuentas con mayor frecuencia de uso. Si no hay registros, indica _"No hay actividad registrada"_.

---

## 5. Módulo 2: Catálogo de Cuentas (Plan de Cuentas)

**Acceso**: Menú lateral → **Catálogo de Cuentas** (`/accounts`).
**Título en pantalla**: **Plan de Cuentas**.

La pantalla se divide en dos paneles:

- **Panel izquierdo (Árbol jerárquico)**: Muestra toda la estructura contable en formato de árbol expandible (`Código - Nombre`). Haga clic en la flecha de una cuenta padre para desplegar sus subcuentas y haga clic sobre cualquier cuenta para seleccionarla.
- **Panel derecho (Panel de gestión)**: Muestra el formulario para crear, editar o eliminar cuentas. Cuando no hay ninguna cuenta seleccionada, muestra el aviso _"Seleccione una cuenta para editar o agregar subcuentas."_.

### Campos del formulario de cuenta

| Campo      | Tipo     | Obligatorio | Opciones / Validación                                                                                         |
| :--------- | :------- | :---------- | :------------------------------------------------------------------------------------------------------------ |
| **Código** | Texto    | Sí          | Código contable de la cuenta (ej. `1`, `1.1`, `1.1.01`). Mensaje si falta: _"El código es requerido"_.        |
| **Nombre** | Texto    | Sí          | Nombre descriptivo de la cuenta. Mensaje si falta: _"El nombre es requerido"_.                                |
| **Tipo**   | Selector | Sí          | `Activo`, `Pasivo`, `Patrimonio`, `Ingresos`, `Gastos`, `Costos`. Mensaje si falta: _"El tipo es requerido"_. |

### Operaciones paso a paso

#### A. Crear una cuenta raíz (primer nivel)

1. Haga clic en el botón **Nueva Cuenta Raíz** ubicado en la esquina superior derecha.
2. En el panel derecho se abrirá el formulario **"Nueva Cuenta Raíz"** con el tipo **Activo** preseleccionado por defecto.
3. Ingrese **Código**, **Nombre** y seleccione el **Tipo** de cuenta.
4. Haga clic en **Guardar** (o en **Cancelar** para cerrar el formulario sin guardar).
5. Verá la notificación _"Cuenta creada exitosamente"_ y la cuenta aparecerá en el árbol izquierdo.

#### B. Agregar una cuenta hija (subcuenta)

1. Seleccione en el árbol izquierdo la cuenta padre bajo la cual desea crear la subcuenta.
2. En la parte superior del panel derecho, haga clic en el botón **Agregar Cuenta Hija**.
3. El formulario cambiará al título **"Agregar Cuenta Hija a: [Nombre de la cuenta padre]"** y preseleccionará automáticamente el mismo **Tipo** de la cuenta padre (puede cambiarlo si fuera necesario).
4. Ingrese el **Código** y el **Nombre** de la nueva subcuenta.
5. Haga clic en **Guardar** (o en **Cancelar** para volver al modo de edición de la cuenta padre).

#### C. Editar una cuenta existente

1. Haga clic sobre la cuenta deseada en el árbol izquierdo.
2. En el panel derecho aparecerá el formulario **"Editar Cuenta"** con los valores actuales.
3. Modifique los campos necesarios y haga clic en **Guardar** (si necesita descartar cambios sin guardar en modo edición, seleccione otra cuenta en el árbol o recargue la vista, ya que el botón **Cancelar** solo cierra los modos de creación de cuenta raíz o subcuenta).

#### D. Eliminar una cuenta

1. Seleccione la cuenta en el árbol izquierdo.
2. En la parte inferior derecha del formulario **"Editar Cuenta"**, haga clic en el botón rojo **Eliminar**.
3. En el cuadro de confirmación **"Eliminar Cuenta"**, verifique el nombre de la cuenta y pulse **Eliminar** para confirmar o **Cancelar** para abortar.

> **Advertencia**: La eliminación de una cuenta no se puede deshacer y puede ser rechazada por el sistema si la cuenta tiene subcuentas o movimientos asociados.

---

## 6. Módulo 3: Asientos Contables

**Acceso**: Menú lateral → **Asientos Contables** (`/journalEntries`).

Este módulo permite registrar y administrar las partidas contables garantizando el cumplimiento del principio de **partida doble**.

### Listado principal y vista de detalle

La tabla principal muestra los asientos de forma paginada (`5`, `10` o `25` filas por página; `10` por defecto):

| Columna         | Descripción                                                                                        |
| :-------------- | :------------------------------------------------------------------------------------------------- |
| **Expandir**    | Flecha (`▼`/`▲`) para desplegar u ocultar las líneas de detalle del asiento sin salir de la tabla. |
| **Código**      | Código identificador del asiento.                                                                  |
| **Fecha**       | Fecha contable del asiento.                                                                        |
| **Descripción** | Concepto o glosa del movimiento.                                                                   |
| **Monto Total** | Total del Debe del asiento con 2 decimales.                                                        |
| **Estado**      | Etiqueta visual: **Posteado** (verde) o **Borrador** (amarillo/naranja).                           |
| **Acciones**    | Botón de lápiz (**Editar**) y botón de papelera (**Eliminar**).                                    |

Al expandir una fila, se muestra la subtabla **"Detalles del Asiento"** con las columnas `Código Cuenta`, `Nombre Cuenta`, `Debe` y `Haber` (las celdas con monto cero muestran `-`). Si todavía no existen movimientos, se muestra _"No hay asientos contables registrados."_.

> **Nota**: Esta pantalla no cuenta con barra de búsqueda ni botón directo para publicar/postear un borrador; los botones **Editar** y **Eliminar** aparecen en todas las filas y el servidor API valida si un asiento posteado o de un periodo cerrado puede modificarse o eliminarse.

### Cómo crear o editar un asiento contable

1. Para crear uno nuevo, haga clic en **Nuevo Asiento** (esquina superior derecha). Para modificar uno existente, haga clic en el icono de **lápiz** en la fila correspondiente.
2. En la ventana modal (**"Nuevo Asiento Contable"** o **"Editar Asiento Contable"**), complete los datos de cabecera:
   - **Fecha**: obligatoria (en un asiento nuevo se inicializa con la fecha de hoy).
   - **Descripción**: obligatoria.
3. Complete las líneas del asiento en la tabla interna (al crear, se inician **2 líneas**):
   - **Cuenta**: seleccione una cuenta del catálogo (`Código - Nombre`; el desplegable lista todas las cuentas aplanadas del árbol contable).
   - **Debe**: monto de cargo (`>= 0`, incrementos de `0.01`).
   - **Haber**: monto de abono (`>= 0`, incrementos de `0.01`).
   - **Exclusión automática Debe/Haber**: si introduce un valor mayor a `0` en **Debe**, el campo **Haber** de esa misma línea pasa automáticamente a `0` (y viceversa).
4. Si necesita más líneas, pulse **Agregar Línea**. Para eliminar una línea sobrante, haga clic en el icono de papelera de esa fila (siempre deben permanecer al menos **2 líneas**).
5. Verifique la fila de totales al pie de la tabla:
   - Los totales de **Debe** y **Haber** se muestran en **verde** cuando el asiento está cuadrado (`Total Debe` igual a `Total Haber` con tolerancia menor a `0.01`).
   - Si existe diferencia, se muestran en **rojo** junto al aviso: _"\* El total del Debe debe ser igual al total del Haber. Diferencia: [monto]"_.
6. Haga clic en **Guardar Asiento** (o **Actualizar Asiento** en modo edición). El botón solo se habilita cuando el asiento está balanceado **y** todas las validaciones del formulario son correctas.

### Reglas de validación del asiento

| Regla                   | Condición obligatoria                                        | Mensaje de validación en pantalla                                  |
| :---------------------- | :----------------------------------------------------------- | :----------------------------------------------------------------- |
| **Fecha**               | No vacía                                                     | _"La fecha es obligatoria"_                                        |
| **Descripción**         | No vacía                                                     | _"La descripción es obligatoria"_                                  |
| **Cuenta por línea**    | Seleccionada en todas las filas                              | _"La cuenta es obligatoria"_                                       |
| **Montos no negativos** | `Debe >= 0` y `Haber >= 0` (obligatorios en cada línea)      | _"El monto no puede ser negativo"_                                 |
| **Mínimo de líneas**    | Al menos `2` líneas                                          | _"Debe haber al menos dos líneas en el asiento"_                   |
| **Líneas con valor**    | Cada línea debe tener `Debe > 0` o `Haber > 0`               | _"Todas las líneas deben tener un monto en el Debe o en el Haber"_ |
| **Partida doble**       | Diferencia absoluta (`abs(Total Debe - Total Haber) < 0.01`) | _"El asiento no está balanceado (Partida Doble)"_                  |

```mermaid
flowchart LR
  A["Completar Fecha y Descripción"] --> B["Completar mínimo 2 líneas<br/>Cuenta + Debe o Haber > 0"]
  B --> C{"¿Total Debe = Total Haber?"}
  C -->|No| D["Totales en rojo +<br/>Muestra diferencia<br/>(botón deshabilitado)"]
  C -->|Sí| E{"¿Todos los campos y<br/>líneas son válidos?"}
  E -->|No| F["Totales en verde,<br/>pero Guardar deshabilitado"]
  E -->|Sí| G["Totales en verde +<br/>Guardar / Actualizar habilitado"]
  G --> H["Notificación de éxito +<br/>Actualiza listado y Dashboard"]
```

### Cómo eliminar un asiento contable

1. Haga clic en el icono rojo de **papelera** en la columna **Acciones** de la fila deseada.
2. En el diálogo **"Eliminar Asiento"** (_"¿Está seguro de que desea eliminar este asiento contable? Esta acción no se puede deshacer."_), haga clic en **Eliminar**.

---

## 7. Módulo 4: Carga Masiva de Asientos

**Acceso**: Menú lateral → **Carga Masiva** (`/batch`).
**Título en pantalla**: **Carga Masiva de Asientos**.

Este módulo permite importar múltiples asientos contables de una sola vez a partir de un archivo de Microsoft Excel y consultar el historial de ejecuciones anteriores.

### Flujo de importación masiva

```mermaid
flowchart LR
  A["1. Descargar Plantilla<br/>PlantillaAsientos.xlsx"] --> B["2. Completar asientos<br/>en Excel"]
  B --> C["3. Seleccionar Archivo<br/>.xlsx / .xls"]
  C --> D["4. Procesar Carga"]
  D --> E["5. Revisar resultado en<br/>Historial de Cargas"]
```

### Procedimiento paso a paso

1. **Descargar la plantilla oficial**:
   - En la tarjeta **"Subir Archivo Excel"**, haga clic en **Descargar Plantilla**.
   - El navegador descargará el archivo `PlantillaAsientos.xlsx` y mostrará la notificación _"Plantilla descargada exitosamente"_.
2. **Preparar el archivo**:
   - Complete el archivo Excel respetando la estructura de columnas definida en la plantilla.
3. **Seleccionar el archivo**:
   - Haga clic en **Seleccionar Archivo** y elija su archivo `.xlsx` o `.xls`.
   - En pantalla aparecerá el nombre del archivo seleccionado y su tamaño en KB (por ejemplo: `Archivo: asientos_enero.xlsx (24.50 KB)`).
4. **Procesar la carga**:
   - Haga clic en **Procesar Carga** (el botón solo se habilita tras elegir un archivo).
   - Durante el envío se muestra un indicador de progreso. Al finalizar correctamente, aparecerá _"Archivo importado exitosamente"_, se limpiará el archivo seleccionado y se refrescará automáticamente el historial (así como los listados de asientos y el Dashboard).

### Historial de Cargas

La tabla inferior **"Historial de Cargas"** muestra de forma paginada (`10`, `25`, `50` o `100` _"Filas por página"_; `10` por defecto) todas las importaciones realizadas (si aún no hay historial, muestra _"No hay registros de cargas masivas."_):

| Columna        | Descripción                                                                  |
| :------------- | :--------------------------------------------------------------------------- |
| **Fecha/Hora** | Fecha y hora local en que se ejecutó la carga.                               |
| **Archivo**    | Nombre del archivo Excel subido.                                             |
| **Registros**  | Cantidad total de registros procesados en el archivo.                        |
| **Éxito**      | Cantidad de registros importados correctamente (mostrado en verde).          |
| **Error**      | Cantidad de registros con error (mostrado en rojo).                          |
| **Estado**     | Indicador visual calculado según el resultado de la carga (ver tabla abajo). |

| Estado         | Color    | Significado                                                                  |
| :------------- | :------- | :--------------------------------------------------------------------------- |
| **Completado** | Verde    | Todos los registros fueron importados sin errores (`0` errores).             |
| **Parcial**    | Amarillo | Se importaron algunos registros correctamente, pero otros presentaron error. |
| **Fallido**    | Rojo     | Ningún registro pudo importarse (`0` éxitos y uno o más errores).            |

---

## 8. Módulo 5: Estados Financieros

**Acceso**: Menú lateral → **Estados Financieros** (`/reports`).
**Título en pantalla**: **Informes Financieros**.

Permite consultar en pantalla y exportar en formatos **Excel (`.xlsx`)** y **PDF (`.pdf`)** los dos estados financieros principales:

1. **Balance General** (pestaña 1)
2. **Estado de Resultados** (pestaña 2)

### Configuración de filtros y modo provisional

Al entrar al módulo o cambiar de pestaña, el informe se carga automáticamente con los valores iniciales de fecha. Si modifica algún criterio, haga clic en **Generar Informe** para aplicar los cambios.

| Control                                 | Pestaña donde aplica | Valor inicial               | Descripción                                                                                                                                                                                               |
| :-------------------------------------- | :------------------- | :-------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fecha de Corte**                      | Balance General      | Fecha actual                | Fecha hasta la cual se consolidan los saldos del balance.                                                                                                                                                 |
| **Fecha Inicio**                        | Estado de Resultados | 1 de enero del año en curso | Fecha inicial del rango de ingresos, costos y gastos.                                                                                                                                                     |
| **Fecha Fin**                           | Estado de Resultados | Fecha actual                | Fecha final del rango consultado.                                                                                                                                                                         |
| **Incluir no publicados (Provisional)** | Ambas pestañas       | Desmarcada                  | Opción compartida entre ambas pestañas. Si se activa y aplica, incluye asientos en estado Borrador/no posteado y muestra el aviso amarillo: _"Informe Provisional: Incluye transacciones no publicadas"_. |
| **Generar Informe**                     | Ambas pestañas       | —                           | Aplica los filtros seleccionados y actualiza la vista en pantalla (así como los parámetros usados por los botones de exportación).                                                                        |

### Contenido de cada estado financiero

#### Balance General

Presenta el encabezado **Balance General — Al [Fecha]** seguido de tres tablas (`Código`, `Cuenta`, `Monto`) y un total final:

1. **Activos** → subtotal **Total Activos**.
2. **Pasivos** → subtotal **Total Pasivos**.
3. **Patrimonio** → detalla cuentas de patrimonio, incluye en cursiva la **Utilidad del Ejercicio** y muestra **Total Patrimonio** (patrimonio + utilidad del ejercicio).
4. **Total Pasivo + Patrimonio** (banda destacada inferior).

#### Estado de Resultados

Presenta el encabezado **Estado de Resultados — Del [Fecha Inicio] al [Fecha Fin]** estructurado en cascada:

1. **Ingresos** → subtotal **Total Ingresos**.
2. **Costos** → subtotal **Total Costos**.
3. **Utilidad Bruta** (bloque resumen).
4. **Gastos** → subtotal **Total Gastos**.
5. **Utilidad Neta** (banda destacada inferior).

### Exportación a Excel y PDF

En la barra de filtros dispone del grupo de botones **Excel** (verde) y **PDF** (rojo):

1. Seleccione la pestaña del informe deseado (**Balance General** o **Estado de Resultados**).
2. Configure la(s) fecha(s) y, si aplica, la casilla **Incluir no publicados (Provisional)**.
3. **Importante**: Haga clic primero en **Generar Informe** para aplicar los filtros actuales (los botones de exportación utilizan los últimos filtros aplicados).
4. Haga clic en **Excel** o **PDF**. Al completarse se descargará el archivo y aparecerá la notificación _"Reporte Excel generado exitosamente"_ o _"Reporte PDF generado exitosamente"_.

| Informe              | Formato | Patrón de nombre del archivo descargado     |
| :------------------- | :------ | :------------------------------------------ |
| Balance General      | Excel   | `BalanceGeneral_YYYYMMDD.xlsx`              |
| Balance General      | PDF     | `BalanceGeneral_YYYYMMDD.pdf`               |
| Estado de Resultados | Excel   | `EstadoDeResultados_YYYYMMDD_YYYYMMDD.xlsx` |
| Estado de Resultados | PDF     | `EstadoDeResultados_YYYYMMDD_YYYYMMDD.pdf`  |

---

## 9. Módulo 6: Periodos Contables

**Acceso**: Menú lateral → **Periodos Contables** (`/periods`).

Administra el ciclo de apertura y cierre de los meses contables para controlar en qué periodos se permiten modificaciones y generar el asiento de cierre correspondiente.

```mermaid
stateDiagram-v2
  [*] --> Abierto: Abrir Nuevo Periodo (Año + Mes)
  Abierto --> Cerrado: Cerrar Periodo + Seleccionar Cuenta de Patrimonio
  Cerrado --> [*]: Bloqueado (Asiento de cierre generado)
```

### Tabla de periodos registrados

| Columna         | Descripción                                                                                                     |
| :-------------- | :-------------------------------------------------------------------------------------------------------------- |
| **Año**         | Año fiscal del periodo.                                                                                         |
| **Mes**         | Nombre del mes en español (`Enero` a `Diciembre`).                                                              |
| **Estado**      | **Abierto** (etiqueta verde) o **Cerrado** (etiqueta roja con icono de candado).                                |
| **Cerrado el**  | Fecha y hora en que se cerró el periodo (`-` si sigue abierto).                                                 |
| **Cerrado por** | Usuario que ejecutó el cierre (`-` si sigue abierto).                                                           |
| **Acciones**    | En periodos abiertos: botón **Cerrar**. En periodos cerrados con asiento de cierre: icono informativo de vista. |

### Cómo abrir un nuevo periodo contable

1. Haga clic en **Abrir Nuevo Periodo** (esquina superior derecha).
2. En el diálogo **"Abrir Nuevo Periodo Contable"**, verifique o edite:
   - **Año**: número entero obligatorio, mínimo `2000` (inicializado con el año actual).
   - **Mes**: número del `1` (enero) al `12` (diciembre), obligatorio (inicializado con el mes actual).
3. Haga clic en **Abrir Periodo**.
4. Recibirá la notificación _"Periodo contable creado exitosamente"_ y el periodo aparecerá listado con estado **Abierto**.

### Cómo cerrar un periodo contable

1. Ubique el periodo en estado **Abierto** y haga clic en el botón **Cerrar** de su fila.
2. En el diálogo **"Cerrar Periodo Contable"**, lea la advertencia de confirmación (aquí el mes aparece en formato numérico, ej. `2026 / 11`):
   > _"Se cerrará el periodo [Año] / [Mes]. Esta acción generará un asiento de cierre y no permitirá más cambios en este periodo."_
3. Seleccione la **Cuenta de Patrimonio para Cierre** (_"Seleccione la cuenta donde se registrará la utilidad/pérdida"_).
   - Este desplegable muestra automáticamente solo las cuentas del catálogo clasificadas como **Patrimonio**.
   - Si no selecciona ninguna, el botón **Confirmar Cierre** permanece deshabilitado (validación: _"Debe seleccionar una cuenta de patrimonio"_).
4. Haga clic en **Confirmar Cierre**.
5. Al finalizar verá _"Periodo contable cerrado exitosamente"_; el periodo cambiará a **Cerrado** y se generará el asiento de cierre contable.

> **Nota de uso**: El icono de ojo (_"Ver Asiento de Cierre"_) en los periodos cerrados indica que existe un asiento de cierre asociado, pero actualmente no abre una vista directa. Para inspeccionar las líneas del asiento de cierre, diríjase al módulo **Asientos Contables** (`/journalEntries`).

---

## 10. Módulo 7: Logs del Sistema

**Acceso**: Menú lateral → **Logs del Sistema** (`/logs`).
**Título en pantalla**: **Logs de Transacciones**.

Ofrece una bitácora auditable de las acciones ejecutadas en el sistema, con filtros instantáneos y paginación (`10`, `25` o `50` filas por página; `10` por defecto).

### Filtros disponibles

- **Acción**: campo de texto para filtrar por el tipo o nombre de acción registrada.
- **Estado**: selector con las opciones:
  - `Todos`
  - `Éxito`
  - `Error`
  - `Advertencia`

Los resultados de la tabla se actualizan automáticamente al modificar cualquiera de los filtros. Si no existen coincidencias, se muestra _"No se encontraron logs."_.

> **Recomendación**: Si estaba navegando en la página 2 o posterior antes de aplicar un filtro y la tabla queda vacía, regrese a la primera página usando las flechas de paginación, ya que el filtro mantiene el número de página actual.

### Columnas de la tabla de auditoría

| Columna        | Descripción                                                                                                   |
| :------------- | :------------------------------------------------------------------------------------------------------------ |
| **Fecha/Hora** | Marca de tiempo local del evento registrado.                                                                  |
| **Usuario**    | Correo electrónico del usuario que realizó la operación.                                                      |
| **Acción**     | Operación ejecutada.                                                                                          |
| **Entidad**    | Nombre de la entidad afectada y, cuando aplica, su identificador entre paréntesis.                            |
| **Estado**     | Etiqueta visual: **Éxito** (verde), **Error** (rojo) o **Advertencia** (amarillo).                            |
| **Detalles**   | Mensaje de error (si ocurrió fallo) o detalle descriptivo del evento (truncado con `...` si excede el ancho). |
| **IP**         | Dirección IP de origen de la solicitud.                                                                       |

---

## 11. Módulo 8: Gestión de Usuarios

**Acceso**: Menú lateral → **Usuarios** (`/users`).
**Título en pantalla**: **Gestión de Usuarios**.

Permite administrar las cuentas de acceso del personal, asignar roles y actualizar contraseñas.

### Búsqueda y listado de usuarios

En la vista principal dispone de dos filtros de actualización inmediata (al escribir se reinicia automáticamente a la primera página):

- **Usuario**: filtra por nombre de usuario.
- **Email**: filtra por dirección de correo electrónico.

La tabla lista a los usuarios con paginación (`5`, `10` o `25` _"Usuarios por página"_; `10` por defecto):

| Columna               | Descripción                                                                      |
| :-------------------- | :------------------------------------------------------------------------------- |
| **Nombre de Usuario** | Identificador de inicio de sesión.                                               |
| **Nombre Completo**   | Nombre y apellido concatenados.                                                  |
| **Email**             | Correo electrónico registrado.                                                   |
| **Roles**             | Etiquetas de roles asignados (el rol `Admin` se resalta en color primario).      |
| **Acciones**          | Icono de lápiz (**Editar Usuario**) e icono de candado (**Cambiar Contraseña**). |

### Roles disponibles

| Rol          | Perfil funcional típico                                               |
| :----------- | :-------------------------------------------------------------------- |
| `Admin`      | Administración general del sistema y gestión de usuarios.             |
| `Accountant` | Operación contable (cuentas, asientos, cargas, reportes, cierres).    |
| `Guest`      | Rol básico / de consulta (seleccionado por defecto al crear usuario). |

> **Nota**: Un usuario puede tener asignado uno o más roles simultáneamente. El menú lateral de `sbcclient` muestra las 8 secciones a todos los usuarios autenticados; las restricciones de permisos por rol se validan en el servidor API (si un usuario no tiene permiso para una operación, el sistema mostrará una notificación de error). La eliminación de usuarios no está disponible desde esta pantalla.

### A. Crear un nuevo usuario

1. Haga clic en **Nuevo Usuario** (esquina superior derecha).
2. Complete el formulario **"Crear Nuevo Usuario"** (los mensajes de validación aparecen al pulsar **Crear**):

| Campo                  | Obligatorio | Reglas de validación                                                                                                                         |
| :--------------------- | :---------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre de Usuario**  | Sí          | _"El nombre de usuario es requerido"_.                                                                                                       |
| **Correo Electrónico** | Sí          | Debe ser un correo válido (_"Ingrese un correo válido"_ / _"El correo es requerido"_).                                                       |
| **Nombre**             | Sí          | _"El nombre es requerido"_.                                                                                                                  |
| **Apellido**           | Sí          | _"El apellido es requerido"_.                                                                                                                |
| **Contraseña**         | Sí          | Campo oculto (sin botón de mostrar). Mínimo **6 caracteres** (_"La contraseña es requerida"_ / _"Mínimo 6 caracteres"_).                     |
| **Roles**              | Sí          | Selección múltiple; debe mantener al menos **1 rol** seleccionado (por defecto: `Guest`). Si queda vacío, el formulario no permite el envío. |

3. Haga clic en **Crear** (o **Cancelar** para volver al listado sin guardar).
4. Si la operación es exitosa, aparecerá _"Usuario creado exitosamente"_ y regresará a la lista actualizada.

### B. Editar un usuario existente

1. En la tabla de usuarios, haga clic en el icono de **lápiz** (_"Editar Usuario"_).
2. En el formulario **"Editar Usuario"**, modifique **Correo Electrónico**, **Nombre**, **Apellido** o **Roles**.
   - El campo **Nombre de Usuario** no puede modificarse y aparece deshabilitado.
   - La contraseña no se edita en esta pantalla.
   - Asegúrese de dejar al menos **1 rol** seleccionado antes de enviar.
3. Haga clic en **Actualizar**. Si la operación es exitosa, verá _"Usuario actualizado exitosamente"_.

### C. Cambiar la contraseña de un usuario

1. En la tabla de usuarios, haga clic en el icono naranja de **candado** (_"Cambiar Contraseña"_).
2. En la pantalla **"Cambiar Contraseña: [Nombre de usuario]"**, complete los campos (los mensajes de validación se muestran al pulsar **Actualizar Contraseña**):

| Campo                          | Obligatorio | Reglas de validación                                                                                                                                                       |
| :----------------------------- | :---------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Contraseña Actual**          | Sí          | _"La contraseña actual es requerida"_.                                                                                                                                     |
| **Nueva Contraseña**           | Sí          | Mínimo **6 caracteres** y diferente a la actual (_"La nueva contraseña es requerida"_ / _"Mínimo 6 caracteres"_ / _"La nueva contraseña debe ser diferente a la actual"_). |
| **Confirmar Nueva Contraseña** | Sí          | Obligatoria y debe coincidir exactamente con la nueva contraseña (_"Confirme la contraseña"_ / _"Las contraseñas no coinciden"_).                                          |

3. Haga clic en **Actualizar Contraseña**. Al completarse, verá _"Contraseña actualizada exitosamente"_ y volverá al listado.

---

## 12. Preguntas Frecuentes y Solución de Problemas

### 1. El sistema me redirigió inesperadamente a la pantalla de Iniciar Sesión

**Causa**: Su sesión expiró y el token de renovación ya no es válido, o se limpiaron los datos del navegador.
**Solución**: Ingrese nuevamente su usuario y contraseña en `/login`.

### 2. El botón "Guardar Asiento" o "Actualizar Asiento" aparece deshabilitado

**Causa**: Alguna regla de validación contable no se cumple todavía.
**Verifique**:

- Que **Fecha** y **Descripción** estén completas.
- Que existan al menos **2 líneas** con una **Cuenta** seleccionada.
- Que **todas** las líneas tengan un monto mayor a `0` en **Debe** o en **Haber** (no deje líneas vacías en `0`).
- Que el **Total Debe** sea exactamente igual al **Total Haber** (los totales deben aparecer en verde).

### 3. El Excel o PDF exportado en Estados Financieros no coincide con las fechas que acabo de cambiar

**Causa**: Los botones **Excel** y **PDF** descargan el reporte con los últimos parámetros aplicados al pulsar **Generar Informe**.
**Solución**: Después de cambiar las fechas o marcar/desmarcar **Incluir no publicados (Provisional)**, haga clic en **Generar Informe** y luego pulse **Excel** o **PDF**.

### 4. No aparecen cuentas en el selector al intentar cerrar un periodo contable

**Causa**: El selector de cierre filtra únicamente cuentas clasificadas bajo el tipo **Patrimonio**.
**Solución**: Vaya a **Catálogo de Cuentas** (`/accounts`), cree al menos una cuenta de tipo **Patrimonio** (por ejemplo, _Utilidades Retenidas_ o _Resultado del Ejercicio_) y regrese a **Periodos Contables**.

### 5. Mi archivo de carga masiva quedó en estado "Parcial" o "Fallido"

**Causa**: Una o varias filas del archivo Excel incumplen el formato de la plantilla, referencian cuentas inexistentes, pertenecen a un periodo cerrado o no cumplen la partida doble.
**Solución**: Descargue nuevamente `PlantillaAsientos.xlsx` con **Descargar Plantilla**, verifique la estructura y consulte **Logs del Sistema** (`/logs`) filtrando por estado **Error** para revisar el detalle del problema.

### 6. ¿Cómo puedo cambiar entre modo oscuro y modo claro?

Haga clic en el icono de **sol** o **luna** en la esquina superior derecha de la barra superior. El cambio es inmediato y se guarda automáticamente para sus próximas visitas.

---

## 13. Glosario

- **Asiento Contable**: Registro de una transacción financiera compuesto por dos o más líneas de débito y crédito cuya suma es idéntica.
- **Asiento en Borrador vs. Posteado**: Un asiento en estado **Borrador** aún no está publicado definitivamente; un asiento **Posteado** ya forma parte de los estados financieros oficiales.
- **Cuenta Raíz / Cuenta Hija**: En el Plan de Cuentas jerárquico, una cuenta raíz es un nodo de nivel superior y una cuenta hija (subcuenta) depende de una cuenta padre.
- **Debe y Haber**: Columnas contables que registran cargos (Debe) y abonos (Haber) sobre las cuentas afectadas por un asiento.
- **Informe Provisional**: Estado financiero generado activando la opción _Incluir no publicados_, útil para proyecciones internas antes de confirmar asientos en borrador.
- **Partida Doble**: Principio contable fundamental que exige que en todo asiento la suma del Debe sea igual a la suma del Haber.
- **Periodo Contable**: Intervalo mensual (`Año`/`Mes`) sobre el cual se agrupan los movimientos y se ejecuta el cierre contable.
- **SPA (`Single Page Application`)**: Aplicación web que actualiza las vistas dinámicamente dentro del navegador sin recargar la página completa.
