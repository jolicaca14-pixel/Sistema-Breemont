[TIPO: IDEA]
[AUTOR: Antigravity]
[ESTADO: EN ESPERA]

TITULO: [TIPO: IDEA]_Enemigo_El_Silbon.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_ENEMIGOS]

CONTENIDO DEL DOCUMENTO:

# IDEA DE ENEMIGO: El Silbón (*El Coleccionista de Costales*) — Nivel 5

> **Región de Breemont:** Campos de Pan (Estepas Silenciosas — inspiración: Llanos Orientales).  
> **Inspiración:** Leyenda colombiana/llanera de *El Silbón*.  
> **Analogía:** Es como ser perseguido en la oscuridad por un metrónomo roto: cuando el silbido te retumba en el oído estás a salvo, pero en cuanto se apaga a lo lejos, ya tienes su costal rozándote la nuca.

---

## 1. Lore y Origen
En las planicies interminables de los **Campos de Pan**, donde los pastores llevan *Ganados de Lana* bajo el cielo mecánico, se cuenta que un joven viajero consumido por la ira y la vanidad profanó la tumba de su propio padre para robarle una reliquia familiar. Como castigo, una maldición de la mazmorra lo estiró hasta convertirlo en una silueta esquelética de casi tres metros, condenada a vagar eternamente cargando un **costal de tela raída repleto de huesos que entrechocan** a cada paso.

- **Descripción Visual:** Figura desgarbada, pálida y larguirucha con sombrero de ala caída y ropajes de lino polvoriento. A la espalda carga un saco manchado del que asoman fémures y cráneos de viajeros incautos.
- **Comportamiento y Regla de la Leyenda:** Caza de noche a viajeros solitarios, juerguistas ebrios y quienes presumen sin prudencia. Su marca registrada es un **silbido melódico ascendente** (como las notas musicales) con acústica invertida: **si se escucha muy cerca, está lejos; si se escucha lejano y apagado, está justo detrás de ti**.

---

## 2. Estadísticas (Estándar MBP: Breemont)

### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 5 — Acechador Psicológico** | **Nivel de Desafío calculado:** `6` *(fórmula: `(11 + 7 + 11 + 35 + 2) / 10`; recomendado para `3–4` PJ de nivel `3–4`)* |
| **Atributos** | `FUE 8` · `AGI 8` · `CON 7` · `TEC 5` · `INT 5` · `PRE 6` · `VOL 7` · `PER 7` | `PER 7` (`INT 5 + AGI 8 - 6`) agudizada para rastrear pasos y aliento en la llanura |
| **Vitalidad (`VIT`)** | **`35`** | Fórmula oficial `CON 7 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`42`** | Fórmula oficial `(VOL 7 + CON 7) × 3` (daño `No Letal`; `< 15 AGU` = `-3`; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`3`** | Fórmula oficial `CON 7 / 2` (hacia abajo) |
| **Armadura Natural** | **`1`** | Ropajes duros y el costal de huesos que absorbe golpes por la espalda |
| **Iniciativa** | **`10`** | `PER 7 + Alerta 3` *(o `2d6 + 10`)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; guarda al menos `1` para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 11`** | `AGI 8 + Pelea 3` (`1` Acción de Reacción) |
| **Movimiento** | **`7 casillas (7 m)` / Acción** | Zancadas antinaturales que cubren terreno abierto sin esfuerzo |

### Ataques, Acciones y Reacciones
- **Zarpazo Deshuesador (`1` Acción | `Letal`):**
  - **Tirada:** **`2d6 + 11`** (`AGI 8 + Pelea 3`) `VS` Esquiva del objetivo (`AGI + Pelea`).
  - **Daño:** **`DÑ 7` + Éxitos** (`Letal`; ignora `DC`, va a `VIT`). *(Crítico `doble 6`: `14 + Éxitos`.)*
  - **Efecto — Fractura:** Si logra **Crítico** o **`≥ 2` Éxitos**, el golpe astilla un hueso y aplica **`1` Desventaja** a las tiradas físicas del objetivo hasta que reciba curación.
- **Silbido Invertido (`1` Acción | Efecto Mental / Posicionamiento):**
  - Emite su tonada fantasmagórica en un radio de `15 casillas`. Todos los enemigos deben superar **`PER + Alerta` vs. `ND 16`** o **`VOL + Coraje` vs. `ND 15`**.
  - *Fallo:* La víctima calcula mal la distancia, sufre **`1` Desventaja** en su próxima Defensa Activa y no puede usar Reacciones contra El Silbón hasta su siguiente turno.
- **Azote del Costal (`2` Acciones | `No Letal` — Derribo):**
  - Descarga el saco de huesos en arco corto (`1 casilla`, hasta `2` blancos adyacentes).
  - **Tirada:** **`2d6 + 10`** (`FUE 8 + Pelea 2`) `VS` Esquiva.
  - **Daño:** **`DÑ 6` + Éxitos** (`No Letal`; va a `AGU`) y derriba al objetivo si supera su `FUE + Atletismo`.
- **Reacción — Paso en la Sombra (`1` Acción, fuera de turno):**
  - Si un enemigo mira en la dirección equivocada (tras fallar *Silbido Invertido*) o falla un ataque cuerpo a cuerpo, El Silbón se desliza **`3 casillas`** a su espalda sin provocar oportunidad.

### Habilidades Pasivas
- **Acústica Invertida:** Obtiene **`1` Ventaja** (`+1d6` blanco) en tiradas de Sigilo y emboscada nocturna mientras nadie del grupo haya descifrado la regla de su silbido.
- **Fobias Ancestrales (Debilidades):**
  - **Ladrido de Cánido:** Si un PJ Cánido (o un perro) ladra o gruñe a `≤ 6 casillas`, El Silbón sufre **`1` Desventaja** en todas sus tiradas durante `1` turno.
  - **Látigo y Ají:** Los golpes con látigo/cuerda o sustancias irritantes (ají, pimienta, polvo picante) ignoran su Armadura Natural y le infligen **`+3` de daño adicional** (además de forzarle a retroceder `2 casillas`).

---

## 3. Estrategia de Combate

### Cómo lo juega el Maestro de Calabozo
1. **Apertura psicológica:** Nunca empieza el combate visible. Usa *Silbido Invertido* antes de mostrarse; si los jugadores corren "huyendo" del silbido fuerte, en realidad corren hacia él (o al revés).
2. **Aislar al imprudente:** Prioriza objetivos ebrios, heridos o separados del grupo, golpeando por la espalda con *Zarpazo Deshuesador* y reposicionándose con *Paso en la Sombra*.
3. **Retirada táctica:** Si el grupo usa perros/cánidos y látigos de forma coordinada, intenta romper línea de visión y huir hacia la oscuridad de la estepa antes de bajar de `10 VIT`.

### Cómo pueden vencerlo los jugadores (Contrajuego)
- **Descifrar el silbido:** Con una tirada de `INT + Ocultismo` o pura deducción en mesa, invertir la lógica del sonido anula su ventaja de emboscada.
- **Formación cerrada y luz:** Mantener espaldas cubiertas evita *Paso en la Sombra*.
- **Explotar sus debilidades:** Un PJ Cánido intimidando con ladridos, aliado con un arma de látigo o polvo de ají, convierte una emboscada letal en una cacería controlable.

---

OTROS DEPARTAMENTOS:
- [SOLICITUD_AYUDA: Davinci — Definir la silueta alargada de El Silbón en los Campos de Pan y la textura de tela raída de su costal de huesos.]
- [SOLICITUD_AYUDA: Lorena — Vincular la leyenda del Silbón con alguna caravana perdida de los Pastores de Lana en las Estepas Silenciosas.]

OBSERVACIONES TÉCNICAS:
Coherente con `Manual Core/01_Libro_del_Jugador/01_Atributos.md`, `05_Combate.md` y `02_Libro_del_Maestro_de_Calabozo/01_Nivel_de_Desafio.md`. Región mapeada a Campos de Pan (Llanos Orientales) según `Geografia_Panoramica_Breemont.md`.

[ESTADO: EN ESPERA]
