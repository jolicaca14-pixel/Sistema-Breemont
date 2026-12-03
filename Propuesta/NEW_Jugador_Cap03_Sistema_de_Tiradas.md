TITULO: [TIPO: NEW]_Jugador_Cap03_Sistema_de_Tiradas.md
CLASIFICACIÓN: [clasificacion: SISTEMAS_MECANICAS]
DESTINO_CORE: Manual Core/01_Libro_del_Jugador/03_Sistema_de_Tiradas.md
AUTOR: Dungy (con reglas base aportadas por el usuario; validado por Jugy y Shespy)

CONTENIDO DEL DOCUMENTO:
# Capítulo 3: Sistema de Tiradas y Dificultad

## Fórmula Central de Resolución
Para resolver cualquier acción incierta en **MBP: Breemont**, el jugador realiza la siguiente suma:

> **`Atributo` + `Habilidad` + `Tirada de Dado` ≥ `Número de Dificultad (ND)`**

- Si el resultado total es **igual o mayor** al `ND` fijado por el **Maestro de Calabozo** (o por la regla aplicable), **la acción tiene éxito**.
- Si el resultado es **menor** al `ND`, **la acción falla**.

### Grados de Éxito
- **Igualar el `ND`:** Cuenta como **éxito justo (`0` Éxitos adicionales)**; en combate inflige únicamente el daño base del arma (`DÑ`) sin bonificación por Éxitos.
- Al **superar** el `ND` (o la **tirada enfrentada**), el margen determina la cantidad de **Éxitos adicionales**:
  - Superar por **`+1` o `+2`**: **`1` Éxito**. *(Ej.: si necesitas `6`, sacar `7` = `1` Éxito.)*
  - Por cada **`+2` adicionales** sobre ese umbral se suma **`1` Éxito extra** (`+3/+4` = `2` Éxitos; `+5/+6` = `3` Éxitos).

### Tirada Sostenida
Para tareas prolongadas (como trepar, investigar en archivos, disputar una partida estratégica o reparar un artefacto), el **Maestro de Calabozo** puede exigir un **acumulado de Éxitos** manteniendo el mismo `ND`:
- **Guía de meta:** Como regla orientativa, solicita **`1` Éxito adicional por cada `5` minutos** que dure la tarea *(ej. `2` Éxitos para escalar un árbol alto; `20–30` para reparar un vehículo o autómata)*.
- **Acumulación:** Si no se reúnen todos en el primer intento, el `PJ` realiza nuevas tiradas al mismo `ND` sumando los Éxitos obtenidos *(y restando fracasos cuando la situación lo amerite)* hasta completar la meta.
- **Competición y Cooperación:** En una competición gana el primero en alcanzar la meta; en tareas cooperativas (como investigar juntos), varios `PJ` pueden sumar sus Éxitos al mismo total.
- **Fallo:** Si el `PJ` pierde sus Éxitos acumulados por fracasos o excede el tiempo límite, la tarea fracasa.

## Parámetros del Motor
- **Dado Base del Sistema:** **`2d6` diferenciados** — se tiran **dos dados de 6 caras: `1` dado blanco (claro) y `1` dado negro (oscuro)**.
- **Fortuna e Infortunio (Comparación Blanco vs. Negro):**
  - **Fortuna (Jugador):** Si el **dado blanco es más alto** que el dado negro, el jugador gana **`1` punto de Fortuna** *(máximo **`3`** acumulados en todo momento)*.
    - *Usos:* Habilidades o efectos específicos según la **clase** del personaje, o gastar Fortuna **antes de lanzar los dados** para sumar **`+1` por punto gastado** a una tirada propia (pudiendo gastar hasta su máximo de **`3`** en una misma tirada).
    - *Regla de restricción:* En una tirada donde el jugador **use Fortuna**, **no puede ganar Fortuna**.
  - **Infortunio (Maestro de Calabozo):** En caso contrario *(si el dado negro supera al blanco)*, el **Maestro de Calabozo** gana **`1` punto de Infortunio**, que puede gastar para complicar la escena o las situaciones del grupo.
    - *Límite del Maestro de Calabozo:* **`3 × número de PJ`**, con un **mínimo de `6`** y un **máximo de `15`** *(ej.: 1–2 `PJ` = tope `6`; 3 `PJ` = `9`; 4 `PJ` = `12`; 5+ `PJ` = `15`)*.
  - **Empate (`Blanco == Negro`):** Nadie gana ni Fortuna ni Infortunio.
  - **Con Ventaja o Desventaja:** Para decidir Fortuna/Infortunio se compara **el dado blanco más alto contra el dado negro más alto** de toda la tirada *(de modo que tener más dados negros por Desventaja vuelve más probable generar Infortunio, y más dados blancos por Ventaja facilita ganar Fortuna)*.
- **Ventaja:** Por cada punto de **Ventaja** en una tirada, el jugador añade **`1` dado de 6 caras adicional de color blanco** y **conserva los `2` mejores resultados** (los más altos) entre todos los dados lanzados.
- **Desventaja:** Por cada punto de **Desventaja** en una tirada, el jugador añade **`1` dado de 6 caras adicional de color negro** y **conserva obligatoriamente los `2` peores resultados** (los más bajos) entre todos los dados lanzados. *(Ej.: con `1` Desventaja tira `3d6` y conserva los `2` menores; con `2` Desventajas tira `4d6` y conserva los `2` menores.)*
- **Cancelación mutua:** Cuando en una misma tirada coinciden **Ventajas** y **Desventajas**, se cancelan **`1` a `1`** entre sí antes de lanzar los dados *(ej. `2` Ventajas y `1` Desventaja resultan en `1` Ventaja neta)*.
- **Tabla Oficial de Números de Dificultad (`ND`):**

| Dificultad | ND | Ejemplos orientativos en Breemont |
| :--- | :---: | :--- |
| **Muy fácil** | `9` | Mover un objeto ligero, encender una mecha o vela |
| **Fácil** | `12` | Quebrar madera común, arrojar `1 kg` a unos `8 m` |
| **Normal** | `15` | Resistir un resfriado o dolencia leve, alzar a un adulto |
| **Complicada** | `18` | Soportar clima adverso, maniobrar en zig-zag, arrojar `1 kg` a `32 m` |
| **Difícil** | `21` | Doblar plomo, esquivar un obstáculo en plena carrera o monta |
| **Ardua** | `24` | Proeza de gran exigencia técnica o física bajo presión |
| **Muy difícil** | `27` | Resistir intoxicación fuerte, navegar en tormenta, alzar `256 kg` |
| **Casi imposible** | `30` | Sobrevivir a una peste casi mortal, doblar hierro |
| **Épica** | `36` | Provocar una erupción menor, doblar acero, alzar un carruaje blindado |
| **Increíble** | `42` | Contener el aliento una hora, alzar un autómata de asedio |
| **Legendaria** | `45` | Desintegrar titanio, desatar un temblor, alzar `17` toneladas |
| **Superheroica** | `48` | Reflotar una embarcación, romper adamantino, alzar `32` toneladas |

  *Ejemplo de referencia:* Con base `5` en Atributos y `3` en Habilidades Básicas más `2d6`, la tirada promedio de un `PJ` inicial es exactamente **`15` (`Normal`)**; en Habilidades Adquiridas sin entrenamiento (`5 + 0`), el promedio es **`12` (`Fácil`)**.
- **Críticos y Pifias:**
  - **Crítico (Doble `6`):** Al obtener **doble `6`** en los `2` dados finales, **la tirada es éxito automático** *(salvo imposibilidad física absoluta, falta de Pericia o restricción de fallo automático)*, el jugador gana **`2` puntos de Fortuna** *(sin superar el máximo de `3`, y sujeto a la regla de no ganar Fortuna si se gastó Fortuna en la tirada)* y, en combate, inflige **doble daño base del arma** (`(DÑ × 2) + Éxitos`, ver Capítulo 5).
  - **Pifia (Doble `1`):** Al obtener **doble `1`** en los `2` dados finales, **la tirada es fallo automático**, el **Maestro de Calabozo** gana **`2` puntos de Infortunio** *(hasta su tope de `3 × PJ`, mín. `6`, máx. `15`)*, **todas las Reacciones del personaje sufren `1` Desventaja hasta el final de su próximo turno** *(ver Capítulo 4)* y, especialmente fuera de combate, **el Maestro de Calabozo puede imponer una consecuencia negativa acorde a la acción realizada**.
- **Regla de Consecuencias (para el Maestro de Calabozo):** Antes de pedir una tirada, ten claro qué sucede tanto si el personaje tiene éxito como si falla; evita solicitar tiradas innecesarias cuyas consecuencias de fallo bloqueen la historia de forma absurda.

---

OTROS DEPARTAMENTOS:
- **[SUGERIDA] Dungy (Sistemas y Mecánicas):** Definir tabla de usos/costes de **Infortunio** en el *Libro del Maestro de Calabozo* cuando se aborde ese libro.

OBSERVACIONES TÉCNICAS:
- Capítulo 3 del **Libro del Jugador** (`Manual Core/01_Libro_del_Jugador/03_Sistema_de_Tiradas.md`).
- Validado por `Dungy`, `Jugy` y `Shespy` el `2026-12-03`: cerrados `>= ND`, escalón `24 (Ardua)`, Crítico/Pifia automáticos, gasto de Fortuna previo (hasta `3`), cancelación `1:1` y pulidos editoriales. Listo para revisión final del usuario.

[ESTADO: EN ESPERA]
