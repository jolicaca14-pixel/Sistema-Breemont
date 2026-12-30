[TIPO: IDEA]
[AUTOR: Antigravity]
[ESTADO: EN ESPERA]

TITULO: [TIPO: IDEA]_Enemigo_Guardian_Laguna_Guatavita.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_ENEMIGOS]

CONTENIDO DEL DOCUMENTO:

# IDEA DE ENEMIGO: El Guardián de la Laguna de Guatavita (*La Sierpe de El Dorado*) — Nivel 7 (Jefe)

> **Región de Breemont:** Cumbre Lacustre entre Olimpia y El Páramo (inspiración: Laguna de Guatavita, Altiplano Cundiboyacense).  
> **Inspiración:** Leyenda muisca de *La Laguna de Guatavita y El Dorado*.  
> **Analogía:** Es un dragón serpiente recubierto de ofrendas hundidas que no custodia el tesoro por avaricia, sino para ahogar a cualquiera que se atreva a tocarlo.

---

## 1. Lore y Origen
En un cráter circular de aguas verde esmeralda oculto entre las cumbres frías de **Olimpia** y los bordes de **El Páramo**, yace una laguna sagrada donde, siglos atrás, los primeros Despiertos arrojaban polvo de oro y reliquias de los Amos como pacto de humildad. En su fondo duerme **La Sierpe de El Dorado**: una serpiente colosal de escamas fundidas con oro antiguo y barro frío que despierta únicamente cuando alguien intenta drenar la laguna, dragar el lecho o robar sus ofrendas.

- **Descripción Visual:** Serpiente titánica de más de doce metros de largo, cuyo cuerpo brilla con destellos metálicos de oro martillado, esmeraldas incrustadas y algas oscuras. Al emerger del agua helada, el reflejo de sus escamas parece multiplicar el oro bajo la superficie.
- **Comportamiento y Regla de la Leyenda:** Ignora a los peregrinos que llegan en silencio o depositan una ofrenda voluntaria. Pero si alguien mete manos, redes o herramientas para saquear el fondo, las aguas se agitan y la Sierpe desata su furia hasta recuperar hasta la última moneda.

---

## 2. Estadísticas (Estándar MBP: Breemont)

### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 7 — Jefe Legendario / Guardián** | **Nivel de Desafío calculado:** `9` *(fórmula: `(14 + 8 + 7 + 60 + 10) / 10`; recomendado para `3–4` PJ de nivel `5–6`)* |
| **Atributos** | `FUE 11` · `AGI 5` · `CON 12` · `TEC 2` · `INT 8` · `PRE 10` · `VOL 10` · `PER 8` | `FUE 11` y `CON 12` (rango sobrenatural); `PER 8` (detecta metal y codicia en la laguna) |
| **Vitalidad (`VIT`)** | **`60`** | Fórmula oficial `CON 12 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`66`** | Fórmula oficial `(VOL 10 + CON 12) × 3` (daño `No Letal`; `< 15 AGU` = `-3`; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`6`** | Fórmula oficial `CON 12 / 2` (hacia abajo) |
| **Armadura Natural** | **`5`** | Escamas gruesas recubiertas de oro fundido y mineral lacustre |
| **Iniciativa** | **`10`** | `PER 8 + Alerta 2` *(o `2d6 + 10`)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 7`** | `AGI 5 + Pelea 2` (`1` Acción de Reacción; confía en su colosal blindaje) |
| **Movimiento** | **Tierra/Orilla:** `4 casillas` / Acción · **Agua:** `8 casillas` / Acción | Ignora Desventaja ambiental en agua profunda |

### Ataques, Acciones y Reacciones
- **Embate de Oro y Escama (`1` Acción | `Letal` — Alcance `2 casillas`):**
  - **Tirada:** **`2d6 + 14`** (`FUE 11 + Pelea 3`) `VS` Esquiva del objetivo (`AGI + Pelea`).
  - **Daño:** **`DÑ 8` + Éxitos** (`Letal`; ignora `DC`, va a `VIT`). *(Crítico `doble 6`: `16 + Éxitos`.)*
- **Ola del Fondo Sagrado (`2` Acciones | Cono de `6 casillas` — `No Letal` + Frío):**
  - Azota la superficie con su cola levantando una ola de agua helada y lodo dorado.
  - **Tirada de Área:** **`2d6 + 12`** (`FUE 11 + Atletismo 1`) `VS` `AGI + Atletismo` o `FUE + Atletismo`.
  - **Daño:** **`DÑ 6` + Éxitos** (`No Letal`; va a `AGU`), empuja **`3 casillas`** hacia la laguna y aplica **Frío Extremo** (`1` Desventaja en la siguiente acción física por hipotermia).
- **Fiebre del Oro (`1` Acción | Efecto Mental — Aura `8 casillas`):**
  - El brillo hipnótico de sus escamas y las reliquias del fondo despierta una codicia irresistible. Todo enemigo visible tira **`VOL + Coraje` vs. `2d6 + 12`** (`PRE 10 + Presencia/Arcano 2`).
  - *Fallo:* El objetivo queda **Cegado por la Codicia** durante `1` turno: en lugar de atacar o defenderse, gasta al menos `1` Acción intentando recoger oro de la orilla o acercarse al agua.
- **Reacción — Anillo de Constricción (`1` Acción, fuera de turno):**
  - Si un enemigo que porta oro robado de la laguna se mueve a `≤ 2 casillas`, la Sierpe intenta enroscarlo (`2d6 + 14` vs. `AGI + Pelea` o `FUE + Atletismo`) dejándolo **Atrapado** (`5` daño `No Letal` por turno + asfixia si está en el agua).

### Habilidades Pasivas
- **Detector de Saqueo:** Obtiene **`1` Ventaja** (`+1d6` blanco) en todos sus ataques contra cualquier personaje que lleve encima tesoros extraídos de la laguna.
- **Debilidad — Escamas Conductoras y Pacto de Ofrenda:**
  - **Fulgomancia / Electricidad:** Su coraza de oro es un conductor perfecto; sufre **`+4` de daño adicional** por ataques eléctricos (ignorando su Armadura Natural de `5`).
  - **Devolver el Oro (Contrajuego Narrativo):** Si el grupo arroja de vuelta todo lo saqueado **más una ofrenda personal de valor**, la Sierpe detiene el combate, recupera la calma y se hunde en el centro de la laguna dejando paso libre.

---

## 3. Estrategia de Combate

### Cómo la juega el Maestro de Calabozo
1. **Advertencia antes del baño de sangre:** El primer turno puede ser dramático y no letal: emerge con *Fiebre del Oro* y una *Ola del Fondo Sagrado* para expulsar a los intrusos.
2. **Prioridad absoluta al ladrón:** Si alguien tomó una reliquia del lecho, la Sierpe concentra toda su presión y *Anillo de Constricción* sobre ese personaje.
3. **Terreno peligroso:** Usa el agua helada como arma; combatir sumergido aplica `1` Desventaja a los PJ mientras la Sierpe se mueve libremente.

### Cómo pueden vencerla los jugadores (Contrajuego)
- **Usar electricidad o armas perforantes:** Su `Armadura 5` absorbe golpes normales; la Fulgomancia o el fuego intenso para ablandar/calentar sus placas rompen su defensa.
- **Soltar el botín si la pelea se complica:** Tirar el oro robado al agua quita su Ventaja de *Detector de Saqueo* y abre la puerta a una tregua.
- **Posición elevada en el cráter:** Pelear desde las rocas altas del borde evita caer en la laguna y reduce el alcance de su *Ola del Fondo Sagrado*.

---

OTROS DEPARTAMENTOS:
- [SOLICITUD_AYUDA: Lorena — Vincular el origen de la Sierpe de Guatavita con las leyendas de los Amos Ausentes y las primeras ofrendas de Olimpia.]
- [SOLICITUD_AYUDA: Colon — Ubicar la Laguna Sagrada en un cráter alto entre la Cordillera Central (Olimpia) y el borde frío de El Páramo.]

OBSERVACIONES TÉCNICAS:
Coherente con `01_Atributos.md` (escala sobrenatural `11–15`), `05_Combate.md`, `01_Nivel_de_Desafio.md` y `Geografia_Panoramica_Breemont.md`.

[ESTADO: EN ESPERA]
