TITULO: [TIPO: NEW]_Bestiario_Subsuelo_El_Comodrilo.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_MECANICAS]
DESTINO_CORE: Manual Core/03_Bestiario/El_Comodrilo.md
AUTOR: Usuario (integrado directamente como canon)

CONTENIDO DEL DOCUMENTO:
# BESTIARIO: El Comodrilo (*Crocodylus Flex*) — Nivel 4

> **Región:** Subsuelo (Aqueronte y el Drenaje Profundo).  
> **Analogía:** Pelear contra un Comodrilo es como luchar contra un sofá cama poseído que intenta plegarse contigo dentro. Es ridículo, hasta que los resortes te perforan la armadura y no puedes respirar.

---

## Descripción y Comportamiento
- **Descripción Visual:** Un **Comodrilo gigantesco** que a primera vista parece un colchón viejo, manchado y empapado flotando en las aguas negras del drenaje. Su superficie "acolchada" es una piel dura de tela sintética y mugre. Al abrir la boca revela filas irregulares de **resortes oxidados y afilados** como colmillos. Sus patas son muñones de madera y resortes que le permiten impulsarse con velocidad aterradora tanto en agua como en tierra.
- **Comportamiento:** Depredador de emboscada. Flota inerte esperando que alguien pise su "superficie blanda" o se acerque a la orilla. Los Escamosos de Aqueronte los cazan por el metal de sus resortes, pero temen su capacidad de asfixiar presas.

---

## Ficha de Combate (Estándar MBP: Breemont)

### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 4 — Depredador Apex** | **Nivel de Desafío calculado:** `7` *(fórmula del Maestro: `(11 + 6 + 7 + 45 + 4) / 10`; recomendado para `3–4` PJ de nivel `3–4`)* |
| **Atributos** | `FUE 9` · `AGI 4` · `CON 9` · `PER 5` · `VOL 6` | `INT 2` (instinto depredador); `PER 5` por sensibilidad a vibraciones en el agua |
| **Vitalidad (`VIT`)** | **`45`** | Fórmula oficial `CON 9 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`45`** | Fórmula oficial `(VOL 6 + CON 9) × 3` (daño `No Letal`; `< 15 AGU` = `-3` a tiradas; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`4`** | Fórmula oficial `CON 9 / 2` (hacia abajo); aplica a todo daño `No Letal` |
| **Armadura Natural** | **`2`** | Piel acolchada de tela sintética dura y mugre (reduce daño `Letal` y `No Letal`) |
| **Iniciativa** | **`7`** | `PER 5 + Alerta 2` *(o `2d6 + 7` si la mesa usa Iniciativa tirada)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 7`** | `AGI 4 + Pelea 3` (`1` Acción de Reacción; suele priorizar su aguante antes que esquivar) |
| **Movimiento** | **Tierra:** `4 casillas (4 m)` / Acción · **Agua:** `7 casillas (7 m)` / Acción | Ignora la Desventaja ambiental por combatir nadando |

### Ataques, Acciones y Reacciones
- **Mordisco de Resortes (`1` Acción | `Letal`):**
  - **Tirada:** **`2d6 + 11`** (`FUE 9 + Pelea 2`) `VS` Esquiva del objetivo (`AGI + Pelea`). *(Cada ataque repetido en el mismo turno acumula `1` Desventaja.)*
  - **Daño:** **`DÑ 6` + Éxitos** (`Letal`; ignora `DC`, se descuenta de `VIT` tras restar Armadura/Escudo). *(Crítico `doble 6`: `12 + Éxitos`.)*
  - **Efecto — Resorte Clavado (Sangrado):** Si logra **Crítico** o **`≥ 2` Éxitos**, un resorte oxidado queda incrustado en la carne y el objetivo sufre **Sangrado (`2` puntos de daño `Letal` a `VIT` al inicio de cada turno)** hasta que alguien gaste **`1` Acción** en extraerlo (`TEC + Medicina` o `FUE + Atletismo` vs. **`ND 15`**) o reciba curación.
- **El Descanso Eterno (`2` Acciones | `No Letal` — Presa y Asfixia):**
  - El Comodrilo se abalanza para aplastar y envolver a una víctima adyacente plegando su cuerpo flexible de colchón.
  - **Tirada:** Enfrentada (`VS`) de **`2d6 + 11`** (`FUE 9 + Pelea 2`) contra **`AGI + Pelea`** o **`FUE + Atletismo`** del objetivo.
  - **Consecuencia (Estado `Atrapado`):** Si gana el Comodrilo, la víctima queda **Atrapada**:
    - *Presión:* Recibe **`6` puntos de daño `No Letal` automático** al inicio de cada uno de sus turnos *(mitigable con `DC` y Armadura; va a `AGU`)*.
    - *Asfixia:* No puede respirar ni realizar acciones que exijan libertad de movimiento. Desde el segundo turno atrapado pierde **`3` puntos adicionales de `AGU` internos** por turno *(ignoran `DC` y Armadura)*. Si su `AGU` llega a `0` (K.O.), la asfixia pasa a restar **`3` puntos de `VIT` por turno** hasta ser liberado.
    - *Escapar:* Cuesta **`1` Acción** y exige superar **`FUE + Atletismo` vs. `ND 18` (`Complicada`)**. Un aliado externo puede intentar abrir el pliegue con la misma tirada, o forzarlo a soltar a la presa infligiendo **`≥ 8` puntos de daño en un solo golpe** (o cualquier daño de **Fuego**).
- **Reacciones Típicas (`1` Acción, fuera de turno):**
  - **Mordisco de Emboscada:** Si una presa entra en alcance cuerpo a cuerpo (`1 casilla`) mientras el Comodrilo está oculto con *Camuflaje de Basura*, ejecuta un **Mordisco de Resortes** con **`1` Ventaja** (`+1d6` blanco).
  - **Repliegue al Drenaje:** Si recibe daño de **Fuego** o pierde `≥ 10 VIT` de un solo ataque estando a `≤ 4 casillas` del agua, se desplaza su movimiento completo hacia las aguas negras para sumergirse.

### Habilidades Pasivas
- **Relleno Absorbente:** Resistencia al daño **`No Letal` / Contundente** y a las **caídas** *(reduce a la mitad, redondeando hacia abajo, el daño `No Letal` que supere su `DC 4` + `Armadura Natural 2`, y reduce a la mitad el daño por caídas)*.
- **Inflamable (Debilidad):** Sufre **doble daño (`×2`)** de **Fuego / Piromancia** *(aplicado antes de restar su Armadura Natural)*. Si prende fuego (fuente de Nivel `5+` o hechizo ígneo), suelta automáticamente cualquier presa de *El Descanso Eterno* y debe usar su siguiente Acción (o Reacción *Repliegue al Drenaje*) para huir al agua.
- **Camuflaje de Basura:** Obtiene **`1` Ventaja** (`+1d6` blanco) en tiradas de **Sigilo / Emboscada** (`AGI 4 + Sigilo 3 = +7`) cuando flota inmóvil en aguas negras o entre desechos del drenaje.

---

## Ecología en el Drenaje (Lore Adicional)
- **El Mito del "Rey King Size":** Los Escamosos de Aqueronte cuentan historias sobre un Comodrilo legendario de tamaño *"King Size"* en lo más profundo de las tuberías, tan grande que bloquea el flujo del agua y tiene joyas de los Amos incrustadas entre sus resortes.
- **Simbiosis:** Las **Ratas Gigantes** a veces usan a los Comodrilos como balsas para cruzar zonas inundadas; el Comodrilo las tolera porque limpian los restos de comida atrapados entre sus resortes.

---

OTROS DEPARTAMENTOS:
- **[COMPLETADA] Dungy (Sistemas y Mecánicas):** Estadísticas migradas al estándar oficial `2d6` blanco/negro, `ND`, `3` Acciones, `VIT`/`AGU`/`DC`, Armadura Natural y Nivel de Desafío de `Manual Core/` (2026-12-12); formato listo como plantilla base para `03_Bestiario/`.
- **[COMPLETADA] Lorena (Lore y Coherencia):** Unificado como Comodrilo gigantesco y único depredador apex del drenaje por decisión directa del usuario (2026-12-12), resolviendo la referencia previa al "Cocodrilo Albino".
- **[SUGERIDA] Davinci (Arte Conceptual):** Ilustración y hoja de diseño del *Crocodylus Flex* y del mítico *Rey King Size*.
- **[SUGERIDA] Jugy (Playtesting y Balance):** Validar en mesa la letalidad del *Mordisco de Resortes* (`DÑ 6 Letal` + Sangrado `2`) y la curva de escape de *El Descanso Eterno* (`ND 18` + asfixia `3 AGU/turno`) frente a un grupo de `3–4` PJ de nivel `3–4`.

OBSERVACIONES TÉCNICAS:
- Primer documento dedicado a `Manual Core/03_Bestiario/` creado en `Propuesta/` y primera plantilla oficial de ficha de monstruo calibrada al motor `MBP: Breemont`.
- Integrado directamente desde el lore y ficha definidos por el usuario; confirmado (2026-12-12) como **Comodrilo gigantesco** y único depredador apex del drenaje (unificado con la referencia previa al "Cocodrilo Albino").
- Revisión mecánica obligatoria de Dungy completada (2026-12-12): eliminados dados ajenos (`1d4`, `1d8`, `2d6` de daño) y términos `d20` (`CD 14`, `PV`, `Acción Principal`); conservada `VIT 45` vía `CON 9 × 5`.

[ESTADO: EN ESPERA]
