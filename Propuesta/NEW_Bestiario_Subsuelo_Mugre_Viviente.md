TITULO: [TIPO: NEW]_Bestiario_Subsuelo_Mugre_Viviente.md
CLASIFICACIÓN: [clasificacion: BESTIARIO_MECANICAS]
DESTINO_CORE: Manual Core/03_Bestiario/Subsuelo_Mugre_Viviente.md
AUTOR: Usuario (integrado directamente como canon)

CONTENIDO DEL DOCUMENTO:
# BESTIARIO: Taxonomía de la Mugre Viviente (Subsuelo / Aqueronte)

> **Región:** Subsuelo (Aqueronte y el Drenaje Profundo).  
> **Analogía:** Entrar en el territorio de estas criaturas es como meter la mano en el desagüe de una ducha que no se ha limpiado en años, pero la suciedad tiene dientes, electricidad y una armadura de hierro oxidado.

---

## 1. El Tapón (Golem de Pelo y Jabón) — Nivel 3 *(Constructo)*
En las zonas donde el flujo de agua se detiene, se acumulan masas de pelo mudado, restos de jabón, huesos pequeños y mugre mágica. Impulsadas por la **Nigromancia residual** de la mazmorra, a veces cobran consciencia.

- **Concepto Visual:** Amalgama humanoide y húmeda de pelo enmarañado y lodo grisáceo que huele a champú podrido y muerte.
- **Comportamiento:** No tiene ojos, pero siente vibraciones en el agua. Busca "limpiar" la zona absorbiendo nuevas criaturas orgánicas en su masa.

### Ficha de Combate (Estándar MBP: Breemont)

#### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 3 — Constructo** | **Nivel de Desafío calculado:** `4` *(fórmula del Maestro: `(9 + 4 + 3 + 30 + 3) / 10`; recomendado para `3–4` PJ de nivel `2–3`)* |
| **Atributos** | `FUE 7` · `AGI 2` · `CON 6` · `PER 4` · `VOL 5` | `INT 1` (nigromancia residual); `PER 4` solo por vibraciones en el agua |
| **Vitalidad (`VIT`)** | **`30`** | Fórmula oficial `CON 6 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`33`** | Fórmula oficial `(VOL 5 + CON 6) × 3` (como Constructo, ignora el `-3` por `< 15 AGU`; a `0 AGU` se desmorona temporalmente) |
| **Defensa Contundente (`DC`)** | **`3`** | Fórmula oficial `CON 6 / 2` (hacia abajo); aplica a todo daño `No Letal` |
| **Armadura Natural** | **`2`** | Masa densa y grasienta de pelo y sebo (reduce daño `Letal` y `No Letal`) |
| **Iniciativa** | **`5`** | `PER 4 + Alerta 1` *(lento y predecible)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 3`** | `AGI 2 + Pelea 1` (`1` Acción de Reacción; torpe, casi nunca esquiva) |
| **Movimiento** | **Tierra:** `3 casillas (3 m)` / Acción · **Agua/Lodo:** `4 casillas (4 m)` / Acción | Ignora la Desventaja ambiental en aguas estancadas |

#### Ataques, Acciones y Reacciones
- **Ahogar en Mugre (`1` Acción | `No Letal` + Corrosión):**
  - **Tirada:** **`2d6 + 9`** (`FUE 7 + Pelea 2`) `VS` Esquiva del objetivo (`AGI + Pelea`). *(Cada ataque repetido en el mismo turno acumula `1` Desventaja.)*
  - **Daño:** **`DÑ 4` + Éxitos** (`No Letal`; mitigable con `DC` y Armadura, se descuenta de `AGU`). *(Crítico `doble 6`: `8 + Éxitos`.)*
  - **Efecto — Jabón Corrosivo (Ácido Nivel `3`):** Si el ataque inflige al menos `1` punto de daño, la pasta cáustica causa **`2` puntos adicionales de daño `Letal` por ácido** a `VIT` *(ignora `DC`)* y obliga a superar **`CON + Atletismo` vs. `ND 15`** en el siguiente turno o sufrir otros `2` puntos de daño `Letal` hasta limpiarse (`1` Acción).
- **Atasco (Efecto de Impacto — Estado `Inmovilizado`):**
  - Cada vez que *Ahogar en Mugre* impacta con **`≥ 1` Éxito**, el objetivo debe superar **`FUE + Atletismo` vs. `ND 15` (`Normal`)** o quedar **Inmovilizado** (pegado a la masa viscosa).
  - *Drenaje de Humedad:* Al inicio de cada turno del Tapón, toda víctima **Inmovilizada** pierde **`2` puntos de `AGU` y `2` puntos de `VIT` fijos** *(drenaje interno, ignora `DC` y Armadura)*, mientras El Tapón recupera **`3` puntos de `VIT`** (hasta su máximo de `30`).
  - *Soltarse:* Cuesta **`1` Acción** y requiere superar **`FUE + Atletismo` vs. `ND 15` (`Normal`)** *(un aliado adyacente puede asistir otorgando `1` Ventaja o intentar arrancarlo con la misma tirada)*. Cualquier daño de **Fuego** sobre El Tapón reseca la mugre y libera automáticamente a las presas al final del turno.
- **Reacción Típica (`1` Acción, fuera de turno):**
  - **Masa Pegajosa:** Si un atacante falla un golpe cuerpo a cuerpo contra El Tapón por `≥ 2` puntos (o saca Pifia), El Tapón intenta absorber su extremidad o arma obligándolo a superar **`FUE + Atletismo` vs. `ND 15`** o quedar **Inmovilizado** (*Atasco*).

#### Habilidades Pasivas
- **Masa Grasienta (Resistencia Física):** Reduce a la mitad (redondeando hacia abajo) todo daño físico (`No Letal` y `Letal` de armas no mágicas) que supere su `Armadura Natural 2` (y `DC 3` si es `No Letal`).
- **Secado Inflamable (Debilidad):** Sufre **doble daño (`×2`)** de **Fuego / Piromancia** *(aplicado antes de restar su Armadura Natural)* y pierde su resistencia física *Masa Grasienta* durante `1` turno al arder *(despidiendo un olor insoportable a pelo quemado y sebo)*.
- **Sentido de Vibración:** Carece de ojos (inmune a ceguera y efectos visuales), pero detecta movimiento en agua o suelo húmedo hasta `8 casillas (8 m)`.

---

## 2. Cardumen de Neones Ciegos (La Luz que Muerde) — Nivel 1 *(Enjambre)*
Pequeños peces de neón de acuarios desechados que mutaron con la energía de la **Fulgomancia** de las baterías y cables rotos que caen al drenaje. Actúan como una sola entidad.

- **Concepto Visual:** Cientos de peces esqueléticos translúcidos que emiten una luz azulada hipnótica; han perdido los ojos, pero generan descargas eléctricas.
- **Comportamiento:** Carroñeros agresivos. Usan su luz para atraer presas en la oscuridad total de Aqueronte y descargan electricidad coordinada para aturdirlas.

### Ficha de Combate (Estándar MBP: Breemont)

#### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 1 — Enjambre** | **Nivel de Desafío calculado:** `3` *(fórmula del Maestro: `(8 + 3 + 10 + 15 + 1) / 10`; ideal en grupo o como apoyo contra `3–4` PJ de nivel `1–2`)* |
| **Atributos** | `FUE 2` · `AGI 7` · `CON 3` · `PER 6` · `VOL 4` | `INT 1` (instinto colectivo); `PER 6` por electrorrecepción en el agua |
| **Vitalidad (`VIT`)** | **`15`** | Fórmula oficial `CON 3 × 5` (al llegar a `0 VIT`, el cardumen se dispersa en pánico) |
| **Aguante (`AGU`)** | **`21`** | Fórmula oficial `(VOL 4 + CON 3) × 3` (a `0 AGU`, el enjambre queda aturdido y huye) |
| **Defensa Contundente (`DC`)** | **`1`** | Fórmula oficial `CON 3 / 2` (hacia abajo) |
| **Armadura Natural** | **`0`** | Cuerpos frágiles compensados por su pasiva de *Naturaleza de Enjambre* |
| **Iniciativa** | **`9`** | `PER 6 + Alerta 3` *(reacción inmediata ante cualquier salpicadura)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 10`** | `AGI 7 + Pelea 3` (`1` Acción de Reacción; muy difíciles de golpear individualmente) |
| **Movimiento** | **Agua:** `6 casillas (6 m)` / Acción · **Tierra:** `0` | Pueden saltar `1 casilla` sobre orillas bajas para morder |

#### Ataques, Acciones y Reacciones
- **Descarga Estática (`1` Acción | `Letal` — Eléctrico):**
  - **Tirada:** **`2d6 + 8`** (`AGI 7 + Pelea 1`) `VS` Esquiva del objetivo (`AGI + Pelea`). *(Cada ataque repetido en el mismo turno acumula `1` Desventaja.)*
  - **Daño:** **`DÑ 3` + Éxitos** (`Letal`, daño eléctrico de Nivel `3`; ignora `DC`, se descuenta de `VIT` tras restar Armadura no conductora). *(Crítico `doble 6`: `6 + Éxitos`.)*
- **Luz Hipnótica (`0` Acciones al iniciar el combate — Efecto Mental):**
  - Al revelarse en la oscuridad de Aqueronte, su resplandor azulado coordinado obliga a todo personaje que pueda ver el cardumen a superar una tirada de **Defensa Mental (`VOL + Coraje` o `VOL + Concentración`) vs. `ND 15` (`Normal`)**.
  - *Fallo:* El objetivo queda fascinado por las luces y **pierde `1` Acción** en su primer ciclo de combate (solo dispone de `2` Acciones ese turno). *(Inmunes si están cegados o evitan mirar el agua.)*
- **Reacción Típica (`1` Acción, fuera de turno):**
  - **Dispersión Rápida:** Si un ataque de objetivo único falla contra el cardumen, puede deslizarse **`2 casillas (2 m)`** en el agua sin provocar oportunidad para rodear a otro objetivo mojado.

#### Habilidades Pasivas
- **Naturaleza de Enjambre:** Ocupa `2×2 casillas` y puede compartir espacio con otras criaturas. **Resistente a golpes individuales** *(reduce a la mitad, redondeando hacia abajo, todo daño de ataques de un solo objetivo; inmune a presas, derribos y sangrado)*, pero **Vulnerable a ataques de área** *(sufre **doble daño `×2`** de explosiones, conos, redes o conjuros de área)*.
- **Frenesí Galvánico:** Obtiene **`1` Ventaja** (`+1d6` blanco) en sus tiradas de *Descarga Estática* contra objetivos con **armadura metálica** (malla, placas, chatarra) o que estén **mojados / sumergidos** *(las armaduras de metal no mitigan este daño eléctrico)*.
- **Electrorrecepción:** Ciegos (inmunes a ceguera e ilusiones visuales), pero perciben señales eléctricas y movimiento en el agua hasta `10 casillas (10 m)`.

---

## 3. La Tortuga de Guerra (Carcasa de Válvula) — Nivel 4 *(Tanque)*
Tortugas que no desarrollaron inteligencia humana como los Escamosos civilizados ("Bajados"), sino gigantismo y una fusión grotesca con la infraestructura de las tuberías.

- **Concepto Visual:** Tortuga caimán del tamaño de un oso cuyo caparazón natural se fusionó con una rueda de válvula de hierro gigante o una tapa de alcantarilla.
- **Comportamiento:** Territoriales y solitarias. Los Escamosos de Aqueronte las respetan como "dioses menores" o bestias de carga si logran domarlas.

### Ficha de Combate (Estándar MBP: Breemont)

#### Perfil Base
| Campo | Valor | Notas de Sistema |
| :--- | :--- | :--- |
| **Nivel de Amenaza** | **Nivel 4 — Tanque** | **Nivel de Desafío calculado:** `6` *(fórmula del Maestro: `(11 + 7 + 5 + 40 + 4) / 10`; amenaza efectiva `7` por su Armadura `5`; recomendado para `3–4` PJ de nivel `3–4`)* |
| **Atributos** | `FUE 9` · `AGI 3` · `CON 8` · `PER 4` · `VOL 7` | `INT 2` (instinto territorial férreo) |
| **Vitalidad (`VIT`)** | **`40`** | Fórmula oficial `CON 8 × 5` (daño `Letal`) |
| **Aguante (`AGU`)** | **`45`** | Fórmula oficial `(VOL 7 + CON 8) × 3` (daño `No Letal`; `< 15 AGU` = `-3`; `0 AGU` = K.O.) |
| **Defensa Contundente (`DC`)** | **`4`** | Fórmula oficial `CON 8 / 2` (hacia abajo); aplica a todo daño `No Letal` |
| **Armadura Natural** | **`5`** | Tapa de alcantarilla / rueda de válvula de hierro fusionada al caparazón (reduce daño `Letal` y `No Letal`) |
| **Iniciativa** | **`5`** | `PER 4 + Alerta 1` *(iniciativa baja; avanza como una fortaleza rodante)* |
| **Acciones** | **`3` por ciclo** | Recarga al final de su turno; las no usadas quedan para Reacciones |
| **Defensa Activa (Esquiva)** | **`2d6 + 5`** | `AGI 3 + Pelea 2` (`1` Acción de Reacción; confía en su blindaje antes que en esquivar) |
| **Movimiento** | **Tierra:** `3 casillas (3 m)` / Acción · **Agua:** `4 casillas (4 m)` / Acción | Pesada pero estable frente a corrientes del drenaje |

#### Ataques, Acciones y Reacciones
- **Mordisco Rompehuesos (`1` Acción | `Letal`):**
  - **Tirada:** **`2d6 + 11`** (`FUE 9 + Pelea 2`) `VS` Esquiva del objetivo (`AGI + Pelea`). *(Cada ataque repetido en el mismo turno acumula `1` Desventaja.)*
  - **Daño:** **`DÑ 7` + Éxitos** (`Letal`; ignora `DC`, se descuenta de `VIT` tras restar Armadura/Escudo). *(Crítico `doble 6`: `14 + Éxitos`; calibrado para ser brutal sin causar one-shot instantáneo.)*
  - **Efecto — Mandíbula de Prensa:** Si logra **Crítico** o **`≥ 2` Éxitos**, abolla o fractura la protección del blanco (reduce en **`1` punto** su Armadura o Escudo hasta ser reparado; acumulable máx. `-2`).
- **Giro de Válvula (`2` Acciones | `No Letal` — Área y Repliegue):**
  - Se retrae dentro de su carcasa metálica y gira con violencia sobre sí misma para golpear a **todos los enemigos adyacentes (`1 casilla`)**.
  - **Tirada de Área:** Una única tirada de **`2d6 + 10`** (`FUE 9 + Atletismo 1`) `VS` la Esquiva (`AGI + Pelea`) de cada objetivo adyacente.
  - **Daño:** **`DÑ 5` + Éxitos** (`No Letal` contundente; mitigable con `DC` y Armadura, va a `AGU`) y empuja **`1 casilla`** atrás a los impactados.
  - **Postura Blindada:** Hasta el inicio de su siguiente turno (o hasta ser volcada), su **Armadura Natural aumenta a `7`** y obtiene **`1` Ventaja** (`+1d6` blanco) en tiradas defensivas y de estabilidad.
- **Reacción Típica (`1` Acción, fuera de turno):**
  - **Retracción de Caparazón:** Ante un impacto entrante (antes de calcular daño), mete extremidades y cabeza en la válvula para reducir el daño recibido en **`2` puntos adicionales** (acumulable con su Armadura Natural).

#### Habilidades Pasivas
- **Roca Inamovible:** Mientras permanezca sobre sus cuatro patas, tiene **`1` Ventaja** (`+1d6` blanco) para resistir empujones, cargas o corrientes de agua.
- **Punto Débil — Volcar (Debilidad):** Si un personaje adyacente gasta **`1` Acción** y supera **`FUE + Atletismo` vs. `ND 18` (`Complicada`)** *(un aliado puede ayudar otorgando `1` Ventaja)*, o si recibe un efecto de **Geomancia** o **Magnetismo** dirigido a voltear su carcasa metálica *(tirada mágica vs. `ND 15` o enfrentada a `FUE 9 + Atletismo 1`)*, la Tortuga queda **Volcada (`Derribada` boca arriba)**:
  - Pierde por completo su **Armadura Natural (`5` → `0`)** al exponer su vientre blando.
  - Sufre **`1` Desventaja** (`+1d6` negro) en todas sus tiradas de Defensa Activa y no puede ejecutar *Giro de Válvula*.
  - Enderezarse le cuesta **`2` Acciones** en su turno *(o `1` Acción si está sumergida en agua profunda)*.

---

## Resumen Ecológico del Drenaje *(Parodia oscura de un acuario sucio)*
- **Depredador Apex:** *El Comodrilo* (mitad colchón, mitad bestia — ver `NEW_Bestiario_Subsuelo_El_Comodrilo.md`).
- **Tanque:** *Tortuga de Guerra / Carcasa de Válvula* (la roca inamovible).
- **Carroñeros:** *Cardumen de Neones Ciegos* (comen lo que los grandes dejan).
- **Descomponedor:** *El Tapón* (recicla la materia orgánica en monstruosidad).

---

OTROS DEPARTAMENTOS:
- **[COMPLETADA] Dungy (Sistemas y Mecánicas):** Las 3 criaturas (*El Tapón*, *Cardumen de Neones Ciegos* y *La Tortuga de Guerra*) fueron migradas al formato oficial `2d6` blanco/negro, `ND`, `3` Acciones, `VIT`/`AGU`/`DC`, Armadura Natural y Nivel de Desafío de `Manual Core/` siguiendo la plantilla de `NEW_Bestiario_Subsuelo_El_Comodrilo.md` (2026-12-12).
- **[SUGERIDA] Davinci (Arte Conceptual):** Ilustraciones de *El Tapón*, *Cardumen de Neones Ciegos* y *La Tortuga de Guerra (Carcasa de Válvula)*.
- **[SUGERIDA] Jugy (Playtesting y Balance):** Validar en mesa la sinergia del drenaje de *Atasco* (`2 AGU + 2 VIT/turno`), la letalidad del *Cardumen* contra PJ con armadura metálica y la curva de *Volcar* (`ND 18`) de *La Tortuga de Guerra*.

OBSERVACIONES TÉCNICAS:
- Documento creado con lore y fichas canon definidas directamente por el usuario para `Manual Core/03_Bestiario/`.
- Revisión mecánica obligatoria de Dungy completada (2026-12-12): eliminados valores temporales `d20` (`+3/+4/+5`, `CD 12/14`, `Defensa 9–20`, `PV 15–40`, `1d4`/`1d6`/`1d8`/`2d8`) y calibradas las 3 fichas bajo el motor oficial `MBP: Breemont`.

[ESTADO: EN ESPERA]
