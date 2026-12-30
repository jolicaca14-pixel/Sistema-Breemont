[TIPO: IDEA]
[AUTOR: Antigravity]
[ESTADO: EN ESPERA]

TITULO: [TIPO: IDEA]_Enemigo_La_Patasola.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_ENEMIGOS]

CONTENIDO DEL DOCUMENTO:

# IDEA DE ENEMIGO: La Patasola (*La Zancada del Cafetal*) — Nivel 4

> **Región de Breemont:** Jardines de Dionisio (Colinas del Éxtasis — inspiración: Eje Cafetero y montes andinos).  
> **Inspiración:** Leyenda colombiana de *La Patasola*.  
> **Analogía:** Es una trampa de oso disfrazada de damisela en apuros; cuando te das cuenta de que solo tiene una pierna, ya dio un salto de diez metros hacia tu garganta.

---

## 1. Lore y Origen
Entre los senderos neblinosos de los **Jardines de Dionisio** y las laderas boscosas que rodean los Picos Centrales, los recolectores evitan adentrarse solos al caer el Sol Falso. Allí acecha **La Patasola**: una criatura maldita que adopta el aspecto de una viajera hermosa y desvalida pidiendo auxilio, hasta que logra apartar a su víctima del camino principal.

- **Descripción Visual:** En su forma verdadera es terrorífica: cabello revuelto, ojos encendidos como tizones, boca rasgada llena de colmillos de felino y **una única pierna musculosa terminada en una pezuña hendida** (como de vaca o res) con la que impulsa saltos imposibles entre troncos y quebradas.
- **Comportamiento y Regla de la Leyenda:** Emite llantos lastimeros para atraer a viajeros confiados o presuntuosos. Una vez cerca, abandona el disfraz, salta sobre su presa para desangrarla y desaparece de un brinco antes de que lleguen refuerzos.

---

## 2. Estadísticas (Estándar MBP: Breemont)

### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 4 — Escaramuzadora / Asesina** | **Nivel de Desafío calculado:** `6` *(fórmula: `(12 + 7 + 12 + 30 + 2) / 10`; recomendado para `3–4` PJ de nivel `3–4`)* |
| **Atributos** | `FUE 8` · `AGI 9` · `CON 6` · `TEC 4` · `INT 5` · `PRE 7` · `VOL 6` · `PER 8` | `PER 8` (`INT 5 + AGI 9 - 6`) |
| **Vitalidad (`VIT`)** | **`30`** | Fórmula oficial `CON 6 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`36`** | Fórmula oficial `(VOL 6 + CON 6) × 3` (daño `No Letal`; `< 15 AGU` = `-3`; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`3`** | Fórmula oficial `CON 6 / 2` (hacia abajo) |
| **Armadura Natural** | **`1`** | Piel tensa y fibrosa; depende de su altísima Esquiva |
| **Iniciativa** | **`11`** | `PER 8 + Alerta 3` *(o `2d6 + 11`; casi siempre actúa primero)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 12`** | `AGI 9 + Pelea 3` (`1` Acción de Reacción) |
| **Movimiento** | **`8 casillas (8 m)` / Acción** | Mediante saltos de una sola pierna; ignora maleza y rocas bajas |

### Ataques, Acciones y Reacciones
- **Mordisco de Colmillos (`1` Acción | `Letal`):**
  - **Tirada:** **`2d6 + 12`** (`AGI 9 + Pelea 3`) `VS` Esquiva del objetivo (`AGI + Pelea`).
  - **Daño:** **`DÑ 7` + Éxitos** (`Letal`; ignora `DC`, va a `VIT`). *(Crítico `doble 6`: `14 + Éxitos`.)*
  - **Efecto — Sangrado:** Si logra **Crítico** o **`≥ 2` Éxitos**, la víctima sufre **Sangrado (`2` puntos de daño `Letal` a `VIT` al inicio de cada turno)** hasta ser atendida (`1` Acción, `TEC + Medicina` vs. `ND 15`).
- **Coz de Pezuña en Salto (`2` Acciones | `Letal` — Carga Aérea):**
  - Salta hasta **`10 casillas`** en línea recta ignorando terreno difícil y cae con su única pezuña sobre un objetivo.
  - **Tirada:** **`2d6 + 11`** (`FUE 8 + Pelea 3`) con **`1` Ventaja** si saltó al menos `4 casillas`.
  - **Daño:** **`DÑ 8` + Éxitos** (`Letal`; va a `VIT`) y derriba al objetivo (`FUE + Atletismo` vs. `ND 16`).
- **Espejismo de Auxilio (`1` Acción, fuera de combate o al inicio | Engaño):**
  - Adopta apariencia humana/despierta atractiva y herida. Detectar el engaño antes de que ataque exige **`PER + Alerta` vs. `2d6 + 10`** (`PRE 7 + Engaño 3`).
- **Reacción — Brinco Evasivo (`1` Acción, fuera de turno):**
  - Si esquiva con éxito un ataque cuerpo a cuerpo, rebota **`4 casillas`** hacia atrás o hacia una rama/roca elevada sin provocar oportunidad.

### Habilidades Pasivas
- **Instinto Depredador:** Obtiene **`1` Ventaja** (`+1d6` blanco) en ataques contra objetivos aislados (sin aliados a `≤ 3 casillas`).
- **Debilidades Tradicionales:**
  - **Olfato de Cánidos:** Los PJ Cánidos (o perros) detectan automáticamente su olor a sangre y tierra podrida, anulando *Espejismo de Auxilio* sin necesidad de tirada.
  - **Fuego y Acero:** Sufre **`+3` de daño adicional** de **Fuego / antorchas** y de **armas de hierro/acero pesadas** (como machetes o hachas). Además, si tiene una fuente de fuego intensa a `≤ 2 casillas`, sufre **`1` Desventaja** al intentar acercarse.

---

## 3. Estrategia de Combate

### Cómo la juega el Maestro de Calabozo
1. **El cebo:** Empieza con *Espejismo de Auxilio* atrayendo a un solo PJ fuera de la luz de la fogata o lejos del grupo.
2. **Golpear y saltar:** Aprovecha su `Iniciativa 11` para abrir con *Coz de Pezuña en Salto* sobre un blanco blando, morder y luego usar *Brinco Evasivo* para salir del alcance cuerpo a cuerpo.
3. **Fragilidad real:** Tiene poca `VIT (30)`. Si el grupo logra rodearla o encender fuego a su alrededor, huye dando saltos gigantescos hacia el barranco.

### Cómo pueden vencerla los jugadores (Contrajuego)
- **No separarse jamás:** Mantener al grupo junto anula *Instinto Depredador* y hace que su emboscada falle.
- **Usar fuego como perímetro:** Antorchas y hogueras reducen su agresividad y castigan su baja vitalidad.
- **Acciones preparadas:** Como entra y sale saltando, preparar ataques de Reacción o trampas/redes para inmovilizar su única pierna destruye su principal defensa (`Esquiva +12`).

---

OTROS DEPARTAMENTOS:
- [SOLICITUD_AYUDA: Davinci — Contrastar visualmente el espejismo sereno de La Patasola con su silueta real de una sola pierna con pezuña en los cafetales de los Jardines de Dionisio.]

OBSERVACIONES TÉCNICAS:
Coherente con `01_Atributos.md`, `05_Combate.md`, `01_Nivel_de_Desafio.md` y `Geografia_Panoramica_Breemont.md`.

[ESTADO: EN ESPERA]
