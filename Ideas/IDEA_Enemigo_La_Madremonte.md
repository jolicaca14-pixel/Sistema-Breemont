[TIPO: IDEA]
[AUTOR: Antigravity]
[ESTADO: EN ESPERA]

TITULO: [TIPO: IDEA]_Enemigo_La_Madremonte.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_ENEMIGOS]

CONTENIDO DEL DOCUMENTO:

# IDEA DE ENEMIGO: La Madremonte (*La Tejedora de Musgo y Raíz*) — Nivel 6

> **Región de Breemont:** Artemisia (La Selva de Tapices — inspiración: Amazonía y Orinoquía).  
> **Inspiración:** Leyenda colombiana de *La Madremonte*.  
> **Analogía:** Enfrentarla es como pelear contra el bosque entero si las alfombras, cortinas y raíces hubieran cobrado rabia porque alguien les arrancó un hilo.

---

## 1. Lore y Origen
En lo profundo de la **Selva de Tapices**, donde los árboles tienen hojas de tela antigua y las lianas son hilos de seda viva, habita **La Madremonte**: una fuerza territorial nacida de la furia acumulada de la selva contra taladores, saqueadores de seda y cazadores furtivos. No es un monstruo movido por hambre, sino un espíritu guardián despiadado que castiga cualquier profanación del ecosistema.

- **Descripción Visual:** Figura femenina colosal y encorvada, cubierta por un manto impenetrable de musgo húmedo, tapices podridos, lianas espinosas y raíces que se arrastran tras ella. Su rostro rara vez se ve entero: solo brillan dos ojos ambarinos entre hojas enmarañadas.
- **Comportamiento y Regla de la Leyenda:** Desorienta a los intrusos moviendo senderos, borrando huellas y desatando aguaceros repentinos. Rara vez ataca a viajeros respetuosos que no dañan la selva, pero persigue sin tregua a quien tala, incendia o roba nidos sin permiso.

---

## 2. Estadísticas (Estándar MBP: Breemont)

### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 6 — Controladora / Jefe de Territorio** | **Nivel de Desafío calculado:** `8` *(fórmula: `(12 + 7 + 6 + 50 + 6) / 10`; recomendado para `3–4` PJ de nivel `4–5`)* |
| **Atributos** | `FUE 9` · `AGI 4` · `CON 10` · `TEC 3` · `INT 7` · `PRE 8` · `VOL 9` · `PER 7` | `PER 7` (sentido radicular en el suelo de la selva) |
| **Vitalidad (`VIT`)** | **`50`** | Fórmula oficial `CON 10 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`57`** | Fórmula oficial `(VOL 9 + CON 10) × 3` (daño `No Letal`; `< 15 AGU` = `-3`; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`5`** | Fórmula oficial `CON 10 / 2` (hacia abajo) |
| **Armadura Natural** | **`3`** | Corteza viva, musgo denso y capas de tapiz trenzado |
| **Iniciativa** | **`8`** | `PER 7 + Alerta 1` *(o `2d6 + 8`)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 6`** | `AGI 4 + Pelea 2` (`1` Acción de Reacción; absorbe impactos antes que esquivar) |
| **Movimiento** | **`5 casillas (5 m)` / Acción** | Ignora terreno difícil de selva, lodo y enredaderas |

### Ataques, Acciones y Reacciones
- **Látigo de Raíz y Espina (`1` Acción | `Letal` — Alcance `3 casillas`):**
  - **Tirada:** **`2d6 + 12`** (`FUE 9 + Pelea 3`) `VS` Esquiva del objetivo (`AGI + Pelea`).
  - **Daño:** **`DÑ 7` + Éxitos** (`Letal`; ignora `DC`, va a `VIT`). *(Crítico `doble 6`: `14 + Éxitos`.)*
  - **Efecto — Enredo:** Si logra **`≥ 2` Éxitos**, el objetivo queda **Inmovilizado** por lianas (`FUE + Atletismo` vs. `ND 16` para soltarse gastando `1` Acción).
- **Tormenta de Crecida (`2` Acciones | Área `4×4 casillas` — `No Letal`):**
  - Invoca un vendaval de lluvia, barro y hojas cortantes.
  - **Tirada de Área:** **`2d6 + 11`** (`VOL 9 + Arcano/Naturaleza 2`) `VS` `AGI + Atletismo` o `FUE + Atletismo` de cada criatura en la zona.
  - **Daño:** **`DÑ 5` + Éxitos** (`No Letal`; va a `AGU`), empuja **`2 casillas`** atrás y convierte el área en **terreno difícil** (cuesta doble movimiento).
- **Bruma de Desorientación (`1` Acción | Efecto Mental):**
  - El follaje se cierra y cambia las referencias visuales. Todo enemigo a `≤ 8 casillas` tira **`PER + Orientación/Alerta` vs. `ND 16`**. Quien falle queda **Desorientado** (`1` Desventaja a ataques a distancia y no puede distinguir aliados de sombras a más de `3 casillas` durante `1` turno).
- **Reacción — Muro de Zarzas (`1` Acción, fuera de turno):**
  - Cuando un enemigo intenta flanquearla o huir a `≤ 4 casillas`, hace brotar espinas en su camino, obligando a superar `AGI + Atletismo` vs. `ND 15` o detener su movimiento y sufrir `3` puntos de daño `Letal`.

### Habilidades Pasivas
- **Regeneración del Tapiz:** Si inicia su turno sobre suelo natural de selva sin haber recibido daño de Fuego el turno anterior, recupera **`3` puntos de `VIT`**.
- **Debilidad — Fuego Seco:** Sufre **doble daño (`×2`)** de **Fuego / Piromancia** (antes de restar Armadura Natural) y pierde su regeneración por `2` turnos.
- **Tregua del Humo (Contrajuego Tradicional):** El humo espeso de **tabaco, incienso o hierbas aromáticas** dispersa su *Bruma de Desorientación* automáticamente y le impone **`1` Desventaja** en tiradas de `VOL` mientras permanezca dentro de la nube.

---

## 3. Estrategia de Combate

### Cómo la juega el Maestro de Calabozo
1. **Control absoluto del campo:** Abre con *Bruma de Desorientación* o *Tormenta de Crecida* para romper la formación del grupo y separar a los atacantes a distancia de los tanques.
2. **Castigo selectivo:** Enfoca sus *Látigos de Raíz* en quien haya dañado el entorno, talado o usado fuego sin control.
3. **Desgaste prolongado:** Aprovecha su `VIT 50`, `Armadura 3` y *Regeneración del Tapiz* para desgastar el `AGU` del grupo hasta dejarlos exhaustos.

### Cómo pueden vencerla los jugadores (Contrajuego)
- **Resolución sin sangre (Diplomacia/Ritual):** Devolver objetos saqueados de la selva, apagar fogatas descontroladas y ofrecer humo de tabaco permite apaciguarla sin pelear hasta la muerte.
- **Cortar la regeneración:** Fuego controlado (antorchas, aceite, Piromancia) frena su curación y rompe su blindaje vegetal.
- **Limpiar la bruma:** Quemar tabaco o hierbas aromáticas neutraliza su control visual y debilita sus conjuros.

---

OTROS DEPARTAMENTOS:
- [SOLICITUD_AYUDA: Davinci — Ilustrar cómo se fusionan el musgo natural y los restos de telas/tapices antiguos en la silueta de La Madremonte en Artemisia.]
- [SOLICITUD_AYUDA: Colon — Marcar un claro sagrado en la Selva de Tapices donde las rutas cambian mágicamente cuando La Madremonte está alerta.]

OBSERVACIONES TÉCNICAS:
Coherente con `01_Atributos.md`, `05_Combate.md`, `01_Nivel_de_Desafio.md` y `Geografia_Oriente_Selva_de_Tapices.md`.

[ESTADO: EN ESPERA]
