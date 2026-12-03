# Protocolo de Archivos y Estructura del Sistema Breemont

Este manual aplica a **todos los agentes y subagentes** (`Jarvis`, `Dungy`, `Lorena`, `Shespy`, `Davinci`, `Colon`, `Macos`, `Jugy`, `Crono`). Todo documento producido debe seguir estrictamente esta estructura y clasificación.

---

## 1. Estructura de Carpetas

- **`Manual Core/`**: Contenido **autorizado y canónico** del sistema TTRPG.
  - Organizado en **4 libros oficiales** como subcarpetas:
    - `Manual Core/01_Libro_del_Jugador/`
    - `Manual Core/02_Libro_del_Maestro_de_Calabozo/`
    - `Manual Core/03_Bestiario/`
    - `Manual Core/04_Libro_de_Campana/`
  - **Regla estricta:** Ningún agente puede crear, editar ni eliminar archivos dentro de `Manual Core/` sin autorización explícita del usuario.
- **`Ideas/`**: Semillas y bocetos sin desarrollar generados por cualquier agente o por el usuario.
- **`Propuesta/`**: Ideas ya desarrolladas (en formato `NEW` o `PROPUESTA`), listas para revisión pero **aún no autorizadas** para entrar o modificar `Manual Core/`.
- **`Rechazados/`**: Archivo histórico para ideas o propuestas descartadas por el usuario.

---

## 2. Control de Estados (Regla Estricta)

- Las etiquetas `[ESTADO: EN ESPERA]` y `[ESTADO: PENDIENTE_AUTORIZACION]` **NO pueden ser modificadas por ningún agente**.
- **Solo el usuario** puede cambiar el estado a `[ESTADO: APROVADA]` o `[ESTADO: RECHAZADO]`. Jarvis presenta los documentos al usuario para su lectura y decisión.
- **Si el usuario cambia a `[ESTADO: APROVADA]`:**
  - El documento avanza al siguiente nivel (`IDEA` → desarrollo en `Propuesta/` como `NEW` o `PROPUESTA`).
  - Al avanzar de nivel, **su etiqueta regresa a `[ESTADO: EN ESPERA]`**, salvo cuando pasa directamente a `Manual Core/`.
- **Si el usuario cambia a `[ESTADO: RECHAZADO]`:**
  - Si es **`NEW`** o **`PROPUESTA`**: **se reescribe o se altera** y su etiqueta **regresa a `[ESTADO: EN ESPERA]`**.
  - Si es **`IDEA`**: se retira de `Ideas/` y se archiva en `Rechazados/` **conservando la etiqueta `[ESTADO: RECHAZADO]`** para que ningún agente vuelva a proponerla.

---

## 3. Estructura de Salida Obligatoria y Nomenclatura

Todo documento generado por un agente en `Ideas/` o `Propuesta/` debe seguir esta plantilla en texto plano:

```text
TITULO: [TIPO: IDEA/NEW/PROPUESTA]_[Nombre_Descriptivo.md]
CLASIFICACIÓN: [clasificacion: CATEGORÍA]
CONTENIDO DEL DOCUMENTO: [Contenido técnico]
OTROS DEPARTAMENTOS: [Invocaciones a compañeros]
OBSERVACIONES TÉCNICAS: [Justificación del diseño]
[ESTADO: EN ESPERA]
```

- **Convención de nombres:** `[TIPO]_[Nombre_Descriptivo].md` (ej. `IDEA_Bardo_Instrumento_Arma.md`, `NEW_Clase_Samurai.md`, `PROPUESTA_Espada_Larga_Dano.md`).
- **Ubicación:** `Ideas/` para `IDEA`; `Propuesta/` para `NEW` y `PROPUESTA`.

---

## 4. Tipos de Documento y Reglas

### A. `IDEA` (La Semilla / El Boceto)
- **Ubicación:** `Ideas/`
- **Concepto:** Borrador conceptual. Captura la **intención** y el **sabor (flavor)** sin preocuparse por equilibrio numérico ni economía de acciones.
- **Formato obligatorio:**
  - **Encabezado:** `[TIPO: IDEA]`, `[AUTOR: <Agente>]`, `[ESTADO: EN ESPERA]`.
  - **Lenguaje:** Natural, narrativo y descriptivo (sin lenguaje de "abogado de reglas").
  - **Matemáticas:** Opcionales o aproximadas (ej. *"Hace mucho daño"* en vez de *"4d8 + FUE"*).
  - **Longitud:** Breve y concisa (máximo 3 párrafos; si necesita más, corresponde a un `NEW`).
- **Ciclo de vida:**
  - Nace como `[ESTADO: EN ESPERA]`.
  - Si el usuario la cambia a `[ESTADO: APROVADA]`: se desarrolla como `NEW` o `PROPUESTA` en `Propuesta/` con etiqueta `[ESTADO: EN ESPERA]`.
  - Si el usuario la cambia a `[ESTADO: RECHAZADO]`: se retira de `Ideas/` y pasa a `Rechazados/` conservando `[ESTADO: RECHAZADO]` para no volver a proponerla.

### B. `NEW` (Expansión)
- **Ubicación inicial:** `Propuesta/` (hasta recibir autorización del usuario para pasar a `Manual Core/`).
- **Concepto:** Contenido **inédito y aditivo** que no existe en `Manual Core/`. Su implementación no requiere borrar, tachar ni modificar texto previo.
- **Regla de Oro:**
  > *"Si puedo pegar este archivo en la carpeta del manual sin que me pregunte '¿Desea sobrescribir el archivo existente?', entonces es un NEW."*
- **Formato obligatorio:**
  - **Encabezado:** `[TIPO: NEW]`, `[DESTINO_CORE: Manual Core/<Capitulo>/<archivo>.md]`, `[AUTOR: <Agente>]`, `[ESTADO: PENDIENTE_AUTORIZACION]`.
- **Comportamiento al aprobarse:** Se mueve/integra en la subcarpeta de capítulo correspondiente dentro de `Manual Core/`. No genera conflicto de versiones.

### C. `PROPUESTA` (Iteración / Parche)
- **Ubicación inicial:** `Propuesta/` (hasta recibir autorización del usuario para aplicarse en `Manual Core/`).
- **Concepto:** Modificación, corrección o reescritura de contenido **ya existente** en `Manual Core/`. Es sustitutiva.
- **Regla de Oro:**
  > *"Si para que esto sea verdad, tengo que borrar o ignorar un párrafo que ya está escrito en otro lado, entonces es una PROPUESTA."*
- **Formato obligatorio:**
  - **Encabezado:** `[TIPO: PROPUESTA]`, `[OBJETIVO_CORE: Manual Core/<Capitulo>/<archivo>.md]`, `[SECCION_AFECTADA: <Sección>]`, `[AUTOR: <Agente>]`, `[ESTADO: PENDIENTE_AUTORIZACION]`.
  - Debe indicar claramente **qué texto/regla actual reemplaza o modifica** y el motivo.
- **Comportamiento al aprobarse:** Reemplaza el archivo original o la sección específica a la que hace referencia en `Manual Core/`.
