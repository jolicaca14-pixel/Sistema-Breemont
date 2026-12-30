[TIPO: IDEA]
[AUTOR: Antigravity]
[ESTADO: EN ESPERA]

TITULO: [TIPO: IDEA]_Enemigo_La_Tunda.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_ENEMIGOS]

CONTENIDO DEL DOCUMENTO:

# IDEA DE ENEMIGO: La Tunda (*La Madre del Molinillo*) — Nivel 3

> **Región de Breemont:** Poseidonia (El Abismo de Niebla — inspiración: Costa Pacífica / Chocó Biogeográfico).  
> **Inspiración:** Leyenda afrocolombiana del Pacífico de *La Tunda*.  
> **Analogía:** Es como seguir la voz de tu mejor amigo entre la niebla espesa, hasta que miras hacia abajo y ves que en vez de pie izquierdo tiene un molinillo de madera girando sobre el barro.

---

## 1. Lore y Origen
En los manglares flotantes y muelles brumosos de **Poseidonia**, donde las nubes púrpuras del Abismo de Niebla se confunden con la humedad del mar, las madres advierten a los jóvenes que nunca sigan a un conocido que se aleje en silencio hacia la espesura. Allí ronda **La Tunda**, una entidad ilusionista que adopta la voz y figura de un ser querido para llevarse a los incautos y sumirlos en un estado de trance dócil llamado **"entundamiento"**.

- **Descripción Visual:** Cambia de rostro para imitar a un aliado, familiar o guía del grupo, pero su ilusión **jamás logra ocultar su pie izquierdo**, que siempre es un **molinillo de madera tallada** (o pata de madera torcida) que deja huellas circulares inconfundibles en el lodo.
- **Comportamiento y Regla de la Leyenda:** No busca una pelea frontal. Separa a un miembro del grupo con engaños, lo aturde con un miasma fétido y lo alimenta con mariscos crudos/encantados para borrar su voluntad y convertirlo en un sirviente perdido en la niebla.

---

## 2. Estadísticas (Estándar MBP: Breemont)

### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 3 — Ilusionista / Control Mental** | **Nivel de Desafío calculado:** `5` *(fórmula: `(10 + 4 + 8 + 30 + 2) / 10`; recomendado para `3–4` PJ de nivel `2–3`)* |
| **Atributos** | `FUE 5` · `AGI 6` · `CON 6` · `TEC 5` · `INT 7` · `PRE 8` · `VOL 8` · `PER 7` | `PER 7` (`INT 7 + AGI 6 - 6`) |
| **Vitalidad (`VIT`)** | **`30`** | Fórmula oficial `CON 6 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`42`** | Fórmula oficial `(VOL 8 + CON 6) × 3` (daño `No Letal`; `< 15 AGU` = `-3`; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`3`** | Fórmula oficial `CON 6 / 2` (hacia abajo) |
| **Armadura Natural** | **`1`** | Ropajes empapados de niebla y fibra de manglar |
| **Iniciativa** | **`9`** | `PER 7 + Alerta 2` *(o `2d6 + 9`)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 8`** | `AGI 6 + Pelea 2` (`1` Acción de Reacción) |
| **Movimiento** | **`6 casillas (6 m)` / Acción** | Se desplaza sin hacer ruido sobre barro, agua baja y niebla |

### Ataques, Acciones y Reacciones
- **Miasma Entundador (`1` Acción | `No Letal` — Gas Tóxico / Trance, alcance `3 casillas`):**
  - Libera una bocanada fétida y soporífera que nubla el juicio.
  - **Tirada:** **`2d6 + 10`** (`VOL 8 + Arcano/Veneno 2`) `VS` **`VOL + Coraje`** (o `CON + Atletismo`) del objetivo.
  - **Daño:** **`DÑ 4` + Éxitos** (`No Letal`; ignora Armadura convencional, va a `AGU`).
  - **Efecto — Entundado:** Si el objetivo falla por **`≥ 2` Éxitos** (o queda con `< 15 AGU`), entra en estado **Entundado** durante tantos turnos como Éxitos obtenidos: camina dócilmente hacia La Tunda, no puede atacarla y obedece órdenes simples como *"sígueme a la niebla"*.
- **Golpe de Molinillo (`1` Acción | `No Letal`):**
  - **Tirada:** **`2d6 + 8`** (`AGI 6 + Pelea 2`) `VS` Esquiva.
  - **Daño:** **`DÑ 4` + Éxitos** (`No Letal`; va a `AGU`) y empuja `1 casilla`.
- **Rostro Conocido (`1` Acción | Ilusión):**
  - Adopta la apariencia y voz de un aliado o PNJ querido. Descubrir la farsa exige **`PER + Alerta` vs. `2d6 + 11`** (`PRE 8 + Engaño 3`). *Pista garantizada:* Quien mire explícitamente sus pies o sus huellas descubre el **pie de molinillo** automáticamente (`ND 10`).
- **Reacción — Paso de Niebla (`1` Acción, fuera de turno):**
  - Al recibir daño, se envuelve en bruma púrpura y retrocede **`3 casillas`** ocultándose si hay niebla o follaje cerca.

### Habilidades Pasivas
- **Velo del Manglar:** Obtiene **`1` Ventaja** (`+1d6` blanco) en tiradas de Sigilo y Engaño en zonas con niebla, penumbra o humedad densa.
- **Debilidad — Ruido Ritual (Tambores, Campanas y Gritos):**
  - Cualquier estruendo rítmico o fuerte a `≤ 8 casillas` (tambores, campanas, disparos al aire, coros de rescate) **rompe inmediatamente el estado *Entundado*** de todos los aliados, disipa *Rostro Conocido* y deja a La Tunda **Aturdida** (pierde `1` Acción y sufre `1` Desventaja en su siguiente turno).

---

## 3. Estrategia de Combate

### Cómo la juega el Maestro de Calabozo
1. **Infiltración previa al combate:** Antes de tirar iniciativa, reemplaza a un PNJ guía o llama desde la niebla con la voz de un PJ ausente para dividir al grupo.
2. **Secuestro, no masacre:** Usa *Miasma Entundador* sobre un solo personaje con `VOL` baja y trata de guiarlo hacia la espesura mientras usa *Paso de Niebla* para esquivar a los guerreros.
3. **Escapar si la descubren:** Si el grupo hace ruido constante y la rodea, intenta huir hacia el Abismo de Niebla.

### Cómo pueden vencerla los jugadores (Contrajuego)
- **Mirar los pies y las huellas:** Revisar el calzado o el rastro en el barro desarma su engaño al instante.
- **Tambores, campanas y ruido coordinado:** Llevar campanas, tambores o armas ruidosas anula el *Entundamiento* y la deja indefensa.
- **Proteger la voluntad:** Mantenerse unidos por una cuerda en la niebla impide que se lleve a un aliado entundado.

---

OTROS DEPARTAMENTOS:
- [SOLICITUD_AYUDA: Davinci — Diseñar el contraste inquietante de su pie izquierdo de molinillo de madera asomando bajo una túnica húmeda de Poseidonia.]
- [SOLICITUD_AYUDA: Lorena — Crear una escena de rescate de un pescador "entundado" en los muelles de Poseidonia.]

OBSERVACIONES TÉCNICAS:
Coherente con `01_Atributos.md`, `05_Combate.md`, `06_Peligros_y_Estados.md` (estados por tirada enfrentada cuya duración equivale a Éxitos) y `Geografia_Occidente_Abismo_de_Niebla.md`.

[ESTADO: EN ESPERA]
