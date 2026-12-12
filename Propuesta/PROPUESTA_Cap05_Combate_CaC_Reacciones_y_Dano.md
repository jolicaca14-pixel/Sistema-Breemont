TITULO: [TIPO: PROPUESTA]_Cap05_Combate_CaC_Reacciones_y_Dano.md
CLASIFICACIÓN: [clasificacion: SISTEMAS_MECANICAS]
OBJETIVO_CORE: Manual Core/01_Libro_del_Jugador/05_Combate.md
SECCION_AFECTADA: ## 2. Ataque Cuerpo a Cuerpo y Defensas (amplía estilos CaC, define Defensa Pasiva, cierra [POR DEFINIR] de Bloqueos con Escudo y Armaduras/Escudos, y precisa la fórmula de Daño)
AUTOR: Dungy (Diseñador de Sistemas y Mecánicas Senior)

CONTENIDO DEL DOCUMENTO:
# Propuesta de Revisión para Cap05: Combate CaC, Reacciones Defensivas y Daño

> Reemplaza y completa la sección `## 2. Ataque Cuerpo a Cuerpo y Defensas` de `Manual Core/01_Libro_del_Jugador/05_Combate.md`, manteniendo coherencia directa con la Economía de `3` Acciones (`Cap. 4` y `PROPUESTA_Cap04_Tabla_Acciones_y_Reacciones.md`) y el motor `2d6` (`Cap. 3`).

---

## 1. Ataque Cuerpo a Cuerpo (`1` Acción)

Al atacar en cuerpo a cuerpo, el personaje elige uno de los **tres estilos de ataque** según su enfoque táctico:

| Estilo | Tirada | Permite apuntar | Identidad y uso táctico |
| :--- | :--- | :---: | :--- |
| **Fuerza Bruta** | `FUE + Pelea` *(desarmado)* o `FUE + Luchar` *(armado)* | **No** | Golpes directos y arrolladores; estilo natural para empujar, derribar o dañar objetos (`PDE`). |
| **Ataque Técnico** | `TEC + Pelea` *(desarmado)* o `TEC + Luchar` *(armado)* | **Sí** | Artes marciales, esgrima y precisión sobre puntos vulnerables. |
| **Florituras** | `PER + Luchar` o `PER + Mano Torpe` | **Sí** | Ataques ágiles con arma blanca, fintas, **Desarmes** y **Paradas**. |

*(Recuerda la regla del Cap. 4: cada ataque adicional en el mismo turno acumula `+1` Desventaja.)*

### Apuntar a Zonas Específicas y Desarme
Solo disponible con **Ataque Técnico**, **Florituras** o **Ataque a Distancia**. El modificador se aplica a la tirada de ataque antes de comparar contra la defensa:

| Objetivo | Modificador | Efecto adicional *(requiere impactar e infligir ≥ `1` de daño, salvo Desarme)* |
| :--- | :---: | :--- |
| **Torso / General** | `0` | Daño normal sin efectos adicionales. |
| **Brazo / Extremidad** | `-2` | **Brazo:** `1` Desventaja en la próxima acción del rival con esa mano. **Pierna:** velocidad reducida a la mitad hasta el final de su próximo turno. |
| **Punto débil de armadura** | `-3` | Ignora la **mitad de la Armadura** del objetivo *(redondeado hacia abajo)*. |
| **Desarme** *(Floritura o Técnico)* | `-3` | No inflige daño; el objetivo suelta el arma u objeto empuñado a `1` casilla de distancia. |
| **Cabeza / Punto vital** | `-4` | Suma **`+2` al Daño Final** *(o ignora `2` puntos de Armadura si el blanco no protege esa zona)*. |

### Resolución sin Reacción (Defensa Pasiva vs. Tirada Enfrentada `VS`)
- **Si el defensor NO gasta Reacción** *(por decisión táctica o por estar en `0` Acciones)*: el ataque se resuelve contra su **Defensa Pasiva (`DP`)**:
  > **`Defensa Pasiva (DP) = 6 + AGI`**
  - *Referencia:* Un `PJ` estándar (`AGI 5`) tiene **`DP 11`**; un personaje ágil (`AGI 8`) tiene **`DP 14`**.
  - **Objetivo sorprendido, inmovilizado o inconsciente:** **`DP 9`** *(Muy fácil)* y no puede declarar Reacciones.
- **Si el defensor gasta `1` Acción en una Reacción Defensiva:** la resolución pasa a ser una **tirada enfrentada (`VS`)** entre el ataque y la Reacción elegida.
- **Regla de empate (`VS` y `DP`):** Coherente con el Cap. 3, **igualar** la `DP` o la tirada defensiva **impacta con `0` Éxitos adicionales** (inflige solo `DÑ`). Para anular el golpe, la defensa debe **superar** el total del atacante.

> *Nota de Jugy (Playtesting):*
> - *Balance `FUE / TEC / PER`: `FUE` queda en desventaja neta frente a `TEC` y `PER` (tira los mismos bonos base, no suma `FUE` al daño y pierde la opción de Apuntar). Sugiero darle un beneficio propio (p. ej., `+1` al `DÑ` en golpes de Fuerza Bruta o empujar/derribar gratis con `≥ 2` Éxitos). Además, vigilar `PER = (INT + AGI) - 6`: en creación puede escalar hasta `10` (`INT 8 + AGI 8`), superando el tope `8` de `FUE`/`TEC` aunque cueste el doble de `PG`.*
> - *Tabla de Apuntar en `2d6`: En campana estrecha (`media 7`), cada `-2` recorta mucho el acierto y resta `~1` Éxito (`-1` daño). Por eso **Cabeza (`-4` → `+2` daño)** suele ser subóptimo frente a golpear al Torso (pierdes `~2` Éxitos para ganar `+2` daño con mucho más riesgo de fallo), salvo para ignorar `2` de Armadura ante blancos blindados o con `DP` baja; **Brazo (`-2`)** y **Desarme (`-3`)** sí rinden muy bien por control.*
> - *Defensa Pasiva (`DP = 6 + AGI`) vs. patrones Nimble: `DP 11` (`AGI 5`) y `DP 14` (`AGI 8`) funcionan bien contra esbirros (`+4/+5`), pero un atacante estándar (`+8`, media `15`) impacta `DP 11` el `91.7 %` de las veces con `+2` Éxitos medios. Frente a jefes preprogramados con `3+` ataques, conviene que sus ataques secundarios usen bonos moderados (`+4` a `+6`) o probar `DP = 7 + AGI` (`12` base) si el castigo pasivo resulta excesivo.*

---

## 2. Reacciones Defensivas y Bloqueos con Escudo

- **Regla base (alineada a Cap. 4):** Declarar una Reacción defensiva cuesta **`1` Acción** de la reserva disponible, se anuncia al recibir el ataque (antes de resolver el daño) y se limita a **1 Reacción defensiva por ataque recibido**.
- **Defensa Mental** *(se mantiene igual)*: `VOL + Coraje` `VS` ataque mental (`VOL/INT + Concentración` ante presiones menores).

| Reacción (`1` Acción) | Tirada (`VS` ataque) | Aplicable a | Resultado y ventaja de estilo |
| :--- | :--- | :--- | :--- |
| **Esquiva Activa** | `AGI + Pelea` *(o `AGI + Atletismo` vs `ND 15` ante obstáculos)* | CaC y a distancia *(solo si tu `INI` supera la del atacante en `≥ 3`)* | Si supera al atacante, **evita todo el daño**. Sufre `1` Desventaja nadando o escalando. |
| **Parada con Arma** | `PER + Luchar` *(o `PER + Mano Torpe`)* | Solo CaC *(requiere arma apta; no contra ataques `MG`/colosales)* | Si supera al atacante, **anula el golpe**. Si supera por **`≥ 3` puntos**, obtienes **`1` Ventaja** en tu próximo ataque CaC contra ese rival antes del final de tu siguiente turno. |
| **Bloqueo con Escudo** | `TEC + Luchar` *(o `FUE + Luchar` con Escudo Pesado)* | CaC **y a distancia** *(sin requisito de `INI`)* | **Si supera:** anula el golpe (**`0` daño**). **Si falla:** el golpe impacta, pero **duplica la reducción del `Escudo` (`Escudo × 2`)** contra ese ataque. |

### Regla Pasiva del Escudo *(Cierre de `[POR DEFINIR]`)*
Mientras el personaje embraza un escudo y está consciente, su valor de **`Escudo`** se resta **siempre de forma pasiva** en la fórmula de daño contra ataques frontales o visibles, **sin gastar Acciones**. El *Bloqueo con Escudo* (`1` Acción) añade la posibilidad de anular el golpe por completo y, en caso de fallo, duplica esa mitigación.

> *Nota de Jugy (Playtesting):*
> - *Dominancia en economía de `3` Acciones (Nimble): **Bloqueo con Escudo** domina claramente el trío: cubre CaC y distancia sin requisitos, reutiliza `Luchar` (ahorro de `PG`), anula si gana y ofrece red de seguridad (`Escudo × 2`) si falla, eliminando el dolor de desperdiciar `1` de tus `3` Acciones.*
> - *Obsolescencia de **Esquiva Activa**: Sin red de seguridad al fallar y exigiendo `Pelea`, queda relegada a builds puras de `AGI`. Crítico: el requisito **`INI ≥ +3` contra ataques a distancia queda obsoleto** bajo la Iniciativa estilo Nimble (siempre inician los `PJ` y los enemigos preprogramados no tiran Iniciativa enfrentada); conviene reemplazarlo por un criterio táctico simple (p. ej., "si ves al tirador y no estás sorprendido").*
> - *Nicho de **Parada con Arma**: Muy buen incentivo de duelista (`1` Ventaja vale `+1.46` de media en `2d6`), aunque superar por `≥ 3` en tiradas parejas ocurre solo `~24 %` de las veces; funciona como opción de riesgo/recompensa frente a la seguridad del Escudo. Recordar en Cap. 4 si *Intercepción* (`1` Acción) permite aplicar el `Escudo` pasivo sin gastar una segunda Reacción.*

---

## 3. Fórmula de Daño: Letal vs. No Letal y Tabla de Protección

### Fórmulas Oficiales
- **Ataque `Letal` *(reduce `VIT`; ignora `DC`)*:**
  > **`Daño Final (VIT) = DÑ + Éxitos - Armadura - Escudo`**
- **Ataque No Letal *(reduce `AGU`; aplica `DC = CON / 2` hacia abajo)*:**
  > **`Daño Final (AGU) = DÑ + Éxitos - DC - Armadura - Escudo`**

### Reglas de Borde
1. **Crítico (Doble `6`):** Duplica **únicamente el daño base del arma (`DÑ × 2`)**, nunca los Éxitos adicionales: `(DÑ × 2) + Éxitos - [DC si aplica] - Armadura - Escudo`. Un Crítico que impacta inflige **al menos `1` punto de daño**, incluso si la protección supera el total.
2. **Daño mínimo en impacto normal:** **`0`** (si `Armadura + Escudo [+ DC]` iguala o supera `DÑ + Éxitos`, la protección absorbe el golpe sin herir al objetivo).
3. **Desbordamiento de `AGU` a `VIT`:** Si el objetivo llega a **`AGU 0`** (cae inconsciente), cualquier daño No Letal adicional recibido mientras siga inconsciente **desborda a `VIT` en proporción `1:1`**.

> *Nota de Jugy (Playtesting — Daño, Crítico y Desbordamiento):*
> - *Daño mínimo `0` vs. `1`: Mínimo **`0`** (con mínimo `1` en Crítico) funciona muy bien con `VIT 25`, porque hace tangible la armadura y premia tácticas como Punto Débil; solo exige controlar el techo de reducción (ver nota bajo la Tabla de Armaduras).*
> - *Riesgo de one-shot en Crítico (`DÑ × 2`): Con `DÑ 6` + `3` Éxitos (`15` bruto), un Crítico no mata de un golpe al `PJ` estándar (`VIT 25`), pero sí puede hacer **one-shot** a un `PJ` frágil (`CON 3` → `VIT 15`) sin armadura o con armas `DÑ 7+` (`17+` bruto). Es tensión aceptable si los esbirros se mantienen en `DÑ 3–5` y `DÑ 7+` se reserva a golpes telegrafiados de jefes.*
> - *Desbordamiento `AGU → VIT` (`1:1`): Acertado y ágil. Con `AGU 30` base más `DC 2`, derribar por daño No Letal ya exige esfuerzo; pasar `1:1` a `VIT` una vez inconsciente evita divisiones extra en mesa y mantiene la amenaza real.*

### Tabla Orientativa de Armaduras y Escudos *(Cierre de `[POR DEFINIR]`)*

| Categoría | Reducción | Ejemplos orientativos | Penalizador sugerido |
| :--- | :---: | :--- | :--- |
| **Sin armadura** | `0` | Ropa común, túnicas | Ninguno |
| **Armadura Ligera** | `1` | Cuero reforzado, gambesón, piel gruesa | Ninguno |
| **Armadura Media** | `2` | Cota de malla, brigandina, escamas naturales | `-1` a tiradas de Sigilo y Nadar |
| **Armadura Pesada** | `4` | Placas completas, coraza rúnica, caparazón pesado | `-1` casilla de movimiento; `1` Desventaja en Sigilo, Nadar y Escalar |
| **Armadura Natural** | `1` a `6+` | Bestias acorazadas, gólems, dragones | Ninguno *(propia de la criatura)* |
| **Escudo Ligero** | `1` *(fallo activo: `2`)* | Broquel, rodela *(ocupa `1` mano)* | Ninguno |
| **Escudo Medio** | `2` *(fallo activo: `4`)* | Escudo redondo, cometa *(ocupa `1` mano)* | `-1` a Sigilo |
| **Escudo Pesado** | `3` *(fallo activo: `6`)* | Escudo torre, pavés *(ocupa `1` mano)* | `-1` casilla de movimiento; `1` Desventaja en Sigilo/Atletismo; exige `FUE ≥ 6` para atacar sin Desventaja |

> *Nota de Jugy (Playtesting — Curvas de Armadura y Escudos):*
> - *Alerta de tanque invulnerable: **Armadura Pesada (`4`) + Escudo Pesado (`3`) = `7` de reducción pasiva fija** (sin gastar Acciones) y **`10` al fallar un Bloqueo** (`4 + 3×2`). Frente a armas ligeras/medias (`DÑ 3–6` + `2` Éxitos = `5–8` bruto), el tanque queda prácticamente inmune sin reaccionar, y en daño No Letal (`+ DC 2–3`) escala a `9–13` de mitigación.*
> - *Ajuste recomendado para prueba de mesa: bajar Armadura Pesada a `3` (`0/1/2/3`), **o** fijar un tope combinado de reducción pasiva (`Armadura + Escudo ≤ 5`), **o** cambiar el fallo de Bloqueo de `× 2` a `Escudo + 2` (evitando el muro de `10`), asegurando además que Punto Débil y armas perforantes atraviesen este techo.*

---

## 4. Ejemplos Numéricos de Mesa

- **Ejemplo A (Defensa Pasiva + Apuntar):** Un esgrimista (`TEC 6 + Luchar 3`) ataca con espada (`DÑ 5`, `Letal`) a un guardia (`AGI 5` → `DP 11`, Armadura Media `2`) que decide **guardar sus Acciones** y no reacciona. El esgrimista apunta a *Punto débil* (`-3`): tira `6 + 3 - 3 + 7 (2d6) = 13` vs `DP 11` → supera por `+2` (`1` Éxito). La Armadura Media se reduce a la mitad (`2 / 2 = 1`). Daño a `VIT`: `5 + 1 - 1 = 5`.
- **Ejemplo B (Bloqueo con Escudo fallido vs. Crítico):** Un bandido saca **Crítico (doble `6`)** con hacha (`DÑ 6`, `Letal`) totalizando `19`. El caballero (`Armadura Pesada 4`, `Escudo Medio 2`) gasta `1` Acción en *Bloqueo con Escudo* y saca `16` (pierde por `3` → `2` Éxitos del atacante). Como bloqueó con escudo, su `Escudo` se duplica (`2 × 2 = 4`). Daño a `VIT`: `(6 × 2) + 2 - 4 - 4 = 6` *(en lugar de `8` sin bloquear o `10` sin escudo)*.

> *Nota de Jugy (Playtesting): Los dos ejemplos son claros y fieles a las fórmulas; el Ejemplo B evidencia justo el riesgo de la tabla anterior: incluso ante un Crítico de hacha (`14` bruto), un caballero con Escudo Medio ya mitiga `8` (y con Escudo Pesado mitigaría `10`, reduciendo un Crítico letal a solo `4` de daño).*

---

## 5. Decisiones Abiertas para el Usuario

1. **Empate en Tirada Enfrentada (`VS`):** ¿Mantener que el empate **impacta con `0` Éxitos** (`Ataque ≥ Defensa`, coherente con Cap. 3) *(Recomendada)*, o hacer que el empate **favorezca al defensor** (anula el golpe)?
2. **Daño mínimo en golpes normales:** ¿Confirmar **mínimo `0`** cuando la Armadura/Escudo absorbe el golpe *(con mínimo `1` solo en Crítico)* *(Recomendada)*, o aplicar **mínimo `1`** en todo impacto?
3. **Desbordamiento de `AGU` a `VIT`:** Cuando un personaje en `AGU 0` recibe más daño No Letal, ¿desborda a `VIT` **`1:1`** *(Recomendada)*, **`2:1`**, o el daño No Letal nunca reduce `VIT`?

> *Nota de Jugy (Playtesting — Recomendaciones de mesa):*
> 1. *Empate en `VS`: **Mantener `Ataque ≥ Defensa` impacta con `0` Éxitos** (evita turnos estancados y preserva la regla única del Cap. 3).*
> 2. *Daño mínimo: **Confirmar mínimo `0`** (y `1` solo en Crítico), **siempre que se acote el combo Armadura Pesada + Escudo Pesado** (tope pasivo `≤ 5` o Armadura Pesada `3`) para no crear tanques invulnerables.*
> 3. *Desbordamiento `AGU → VIT`: **Confirmar `1:1`** (cero fricción matemática en mesa y mantiene el peligro tras quedar inconsciente).*

---

OTROS DEPARTAMENTOS:
- **[COMPLETADA] Jugy (Playtesting):** Anotaciones en cursiva integradas debajo de cada sección.
- **[OBLIGATORIA] Shespy (Edición y Estilo):** Auditar claridad terminológica y coherencia de redacción antes de integrar en `05_Combate.md`.

OBSERVACIONES TÉCNICAS:
- `DP = 6 + AGI` sitúa al defensor promedio (`AGI 5`) en `DP 11` frente a una media activa de `15`, asegurando que gastar `1` Acción en Reacción reduzca significativamente tanto la probabilidad de impacto como los Éxitos enemigos.
- Los valores de Armadura (`0/1/2/4`) y Escudo (`1/2/3`) están calibrados para `VIT` inicial `25` y armas de `DÑ 3–7`, evitando muros invulnerables y dando valor táctico real a apuntar a puntos débiles y usar armas pesadas.
- **[REQUIERE REVISIÓN]** Pendiente de validación obligatoria por Jugy y Shespy antes de autorización final del usuario.

[ESTADO: EN ESPERA]
