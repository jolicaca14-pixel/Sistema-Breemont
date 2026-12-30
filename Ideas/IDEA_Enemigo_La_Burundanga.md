[TIPO: IDEA]
[AUTOR: Antigravity]
[ESTADO: EN ESPERA]

TITULO: [TIPO: IDEA]_Enemigo_La_Burundanga.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_ENEMIGOS]

CONTENIDO DEL DOCUMENTO:

# IDEA DE ENEMIGO: La Burundanga (*La Sombra del Borrachero*) — Nivel 3

> **Región de Breemont:** Jardines de Dionisio (cultivos prohibidos de la *Hierba del Olvido*) y callejones nocturnos de Olimpia / Puerto Hermes.  
> **Inspiración:** La advertencia real colombiana sobre *la burundanga* (escopolamina / flor de borrachero), adaptada como enemigo botánico-alquímico de infiltración.  
> **Analogía:** No te vence a golpes ni con magia ruidosa: te pide la hora, te sopla un polvo dulce a la cara y diez minutos después le entregas voluntariamente tus armas, tus monedas y tus secretos sin recordar siquiera su rostro.

---

## 1. Lore y Origen
En los invernaderos clandestinos de los **Jardines de Dionisio** y los bajos fondos controlados por el **Gremio de las Sombras**, circula un terror más silencioso que cualquier monstruo de la selva: **La Burundanga** (también llamada *La Sombra del Borrachero*). Puede usarse en mesa como una **criatura simbiótica nacida de flores de borrachero mutadas por la magia de la mazmorra** o como un **agente alquimista de élite** que viste capas impregnadas de polen narcótico.

- **Descripción Visual:** Silueta delgada y elegante envuelta en un manto de pétalos colgantes blanco-amarillentos (como campanas de borrachero) que desprenden un aroma dulce y empalagoso. En su versión monstruosa, su rostro está cubierto por estambres dorados que exhalan nubes invisibles de polvo.
- **Comportamiento y Regla de la Leyenda:** Jamás busca una pelea justa. Se acerca en tabernas, mercados o caminos fingiendo pedir ayuda, ofreciendo una bebida, un folleto o una flor. Una vez que el blanco inhala el polen, anula su voluntad para saquearlo o usarlo contra sus propios aliados.

---

## 2. Estadísticas (Estándar MBP: Breemont)

### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 3 — Infiltrador / Manipulador Químico** | **Nivel de Desafío calculado:** `4` *(fórmula: `(10 + 4 + 10 + 25 + 0) / 10`; amenaza efectiva `5` por control mental; recomendado para `3–4` PJ de nivel `2–3`)* |
| **Atributos** | `FUE 4` · `AGI 7` · `CON 5` · `TEC 8` · `INT 7` · `PRE 7` · `VOL 8` · `PER 8` | `PER 8` (`INT 7 + AGI 7 - 6`) |
| **Vitalidad (`VIT`)** | **`25`** | Fórmula oficial `CON 5 × 5` (daño `Letal`; muy frágil en combate directo) |
| **Aguante (`AGU`)** | **`39`** | Fórmula oficial `(VOL 8 + CON 5) × 3` (daño `No Letal`; `< 15 AGU` = `-3`; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`2`** | Fórmula oficial `CON 5 / 2` (hacia abajo) |
| **Armadura Natural** | **`0`** | Sin blindaje; depende de sigilo, disfraz y Esquiva |
| **Iniciativa** | **`11`** | `PER 8 + Alerta 3` *(o `2d6 + 11`; golpea primero con polen y desaparece)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 10`** | `AGI 7 + Pelea 3` (`1` Acción de Reacción) |
| **Movimiento** | **`6 casillas (6 m)` / Acción** | Ágil entre multitudes, callejones y vegetación |

### Ataques, Acciones y Reacciones
- **Soplo del Borrachero (`1` Acción | `No Letal` — Toxina Nivel `7`, alcance `2 casillas`):**
  - Sopla una nube casi invisible de polen de escopolamina hacia el rostro del objetivo.
  - **Tirada:** **`2d6 + 10`** (`TEC 8 + Puntería/Alquimia 2`) `VS` Esquiva (`AGI + Pelea`) o `CON + Atletismo` (si el blanco no esperaba el ataque).
  - **Daño:** **`DÑ 4` + Éxitos** (`No Letal`; ignora Armadura convencional, va a `AGU`).
  - **Efecto — Voluntad Anulada (Sugestionado):** Quien reciba daño debe superar **`VOL + Coraje` vs. `ND 18`** (o tirada enfrentada contra `VOL 8 + Manipulación 2`). Si falla, entra en estado **Sugestionado** durante tantos turnos como Éxitos: pierde iniciativa propia, responde con la verdad y obedece una orden no suicida (*"suelta tu arma"*, *"dame la llave"*, *"camina fuera de la taberna"*). Al despertar, **no recuerda nada** de lo ocurrido.
- **Espina Sedante (`1` Acción | `Letal` — Cuerpo a cuerpo):**
  - **Tirada:** **`2d6 + 10`** (`TEC 8 + Pelea 2`) `VS` Esquiva.
  - **Daño:** **`DÑ 3` + Éxitos** (`Letal`; va a `VIT`) + **`3` puntos de daño `No Letal`** a `AGU` por toxina inoculada.
- **Velo de Pétalos (`2` Acciones | Área `3×3 casillas`):**
  - Sacude su manto llenando la zona de polvo narcótico durante `2` turnos. Toda criatura sin protección respiratoria que inicie su turno dentro tira **`CON + Atletismo` vs. `ND 17`** o pierde `4` puntos de `AGU` y sufre `1` Desventaja en tiradas de `VOL`.
- **Reacción — Desvanecerse entre la Gente (`1` Acción, fuera de turno):**
  - Si un enemigo falla un ataque contra ella o entra en estado *Sugestionado*, retrocede **`3 casillas`** y puede tirar Sigilo (`AGI 7 + Sigilo 3`) para perderse en la multitud o la sombra.

### Habilidades Pasivas
- **Inmunidad Narcótica:** Inmune a drogas, venenos inhalados, encantamientos de sueño y efectos de la *Hierba del Olvido*.
- **Debilidad — Viento, Máscaras y Fuego:**
  - **Corrientes de Aire / Aeromancia:** Cualquier ráfaga de viento dispersa al instante *Velo de Pétalos* y otorga **`1` Ventaja** para esquivar *Soplo del Borrachero*.
  - **Protección Respiratoria:** Un pañuelo húmedo, máscara o aguantar la respiración otorga **`+3` (o `1` Ventaja)** para resistir el polen.
  - **Cuerpo de Papel y Polen:** Sufre **doble daño (`×2`)** de **Fuego / Piromancia** (su manto seco arde al instante) y cae rápido si la atrapan cuerpo a cuerpo (`VIT 25`, `Armadura 0`).

---

## 3. Estrategia de Combate

### Cómo la juega el Maestro de Calabozo
1. **Trampa social primero:** Actúa mejor en escenas urbanas o de campamento: ofrece un mapa, una bebida o pide ayuda para acercarse a `≤ 2 casillas` sin levantar sospechas.
2. **Neutralizar al más peligroso:** Apunta *Soplo del Borrachero* al guerrero más fuerte del grupo para ordenarle que suelte su arma o bloquee a sus propios aliados.
3. **Huir apenas haya resistencia:** No se queda a intercambiar golpes. Con `VIT 25`, si el grupo resiste el polen y la acorrala, arroja *Velo de Pétalos* y escapa.

### Cómo pueden vencerla los jugadores (Contrajuego)
- **Regla de oro de la calle:** No aceptar bebidas abiertas, papeles sospechosos ni flores de desconocidos evita la emboscada inicial por completo.
- **Cubrirse boca y nariz / pelear a distancia:** Mantenerse a más de `3 casillas`, usar pañuelos húmedos o viento (Aeromancia) anula su principal amenaza.
- **Foco rápido:** En cuanto pierde el factor sorpresa, `2` golpes sólidos o un ataque de fuego la derriban casi de inmediato.

---

OTROS DEPARTAMENTOS:
- [SOLICITUD_AYUDA: Lorena — Vincular a La Burundanga con el tráfico clandestino de la *Hierba del Olvido* entre los Jardines de Dionisio y el Gremio de las Sombras en Olimpia.]
- [SOLICITUD_AYUDA: Davinci — Diseñar el manto de pétalos colgantes de borrachero (`Brugmansia`) en versión criatura simbiótica y versión asesino urbano.]

OBSERVACIONES TÉCNICAS:
Coherente con `01_Atributos.md`, `05_Combate.md`, `06_Peligros_y_Estados.md` (Tóxicos / Drogas Nivel `7` descontados de `AGU`) y `01_Nivel_de_Desafio.md`.

[ESTADO: EN ESPERA]
