TITULO: [TIPO: PROPUESTA]_Cap05_Playtest_Balance_Combate.md
CLASIFICACIÓN: [clasificacion: PLAYTESTING_QA]
OBJETIVO_CORE: Manual Core/01_Libro_del_Jugador/05_Combate.md
SECCION_AFECTADA: §1 Esquivar a Distancia, §2 Cálculo de Daño y Ataques Cuerpo a Cuerpo, §3 Regla Opcional (Combate Simplificado) y §4 Modos de Disparo (FR/FA)
AUTOR: Jugy (Playtester y QA de Mesa)

CONTENIDO DEL DOCUMENTO:
# Propuesta de Playtest y Balance para Cap05 (Combate)

> *"En papel la fórmula `DÑ + Éxitos` se ve limpia; en mesa, un Crítico con arma pesada borra a un PJ estándar de un golpe y la regla simplificada los mata a todos en el turno 1."* — Jugy

---

## 1. Parámetros y Suposiciones de Simulación
Como los catálogos de armas y armaduras siguen `[POR DEFINIR]`, las simulaciones se ejecutan sobre los valores canónicos de `Cap01`, `Cap03`, `Cap04` y `Cap06`, usando arquetipos orientativos de equipo:

- **Perfiles de `PJ` (creación):**
  - **Frágil (`CON 3, VOL 5`):** `VIT 15` | `AGU 24` *(Cansancio `< 15 AGU` tras `10` de daño)* | `DC 1`.
  - **Estándar (`CON 5, VOL 5`):** `VIT 25` | `AGU 30` *(Cansancio tras `16` de daño)* | `DC 2`.
  - **Tanque (`CON 8, VOL 5`):** `VIT 40` | `AGU 39` *(Cansancio tras `25` de daño)* | `DC 4`.
- **Motor (`2d6`):** Media `7.00`. Crítico (doble `6`): **`2.78 %`** normal | **`7.41 %`** con `1` Ventaja | **`13.19 %`** con `2` Ventajas.
- **Tirada estándar de combate:** Promedio `+8` (`Atrib 5 + Hab 3`, media `15`); Especialista `+13` (`Atrib 8 + Hab 5`, media `20`). Contra `ND` pasivo `12` (propuesto en Cap04) genera **`2` Éxitos** (estándar) o **`4` Éxitos** (especialista); en tirada enfrentada `VS` equilibrada genera **`1–2` Éxitos**.
- **Arquetipos de Daño de Arma (`DÑ`) probados:** Ligera **`DÑ 4`** | Media **`DÑ 7`** | Pesada **`DÑ 10`**. Armadura base de prueba: `0` (sin armadura) y `2` (ligera).

---

## 2. Simulación de TTK / TTKO (Letal vs. No Letal)

*Asumiendo `2` Éxitos por impacto normal (`Armadura = 0`) y economía de `3` Acciones (`1–2` impactos efectivos por turno).*

| Arma (`DÑ`) | Daño/Impacto Letal | TTK `PJ` Estándar (`VIT 25`) | TTK `PJ` Tanque (`VIT 40`) | Daño Crítico Letal (`DÑ×2 + 5 Éx.`) | TTKO No Letal `PJ` Estándar (`AGU 30, DC 2`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Ligera (`4`)** | `6` | `5` impactos (`3–4` turnos) | `7` impactos (`4–5` turnos) | `13` | `8` impactos (Cansancio al `4.º`) |
| **Media (`7`)** | `9` | `3` impactos (`1.5–2` turnos) | `5` impactos (`3` turnos) | `19` *(mata Frágil)* | `5` impactos (Cansancio al `3.º`) |
| **Pesada (`10`)** | `12` *(Esp: `14`)* | **`2–3` impactos (`1–1.5` turnos)** | `3–4` impactos (`2` turnos) | **`25` (ONE-SHOT Estándar)** | `3` impactos (Cansancio al `2.º`) |

**Conclusión de TTK:**
- Con armas ligeras/medias el ritmo de combate (`3–4` turnos) es tenso y jugable.
- Con **armas pesadas (`DÑ 9–10+`)** o **Críticos Letales**, el TTK colapsa a **`1` solo golpe / `1` solo turno**, agravado porque `0 VIT` equivale a **muerte instantánea** (`Cap01`) sin estado intermedio.

---

## 3. Hallazgos Confirmados en Mesa (Priorizados por Impacto)

### [CRÍTICO 1] Regla Opcional (Combate Simplificado) — Rotura Matemática Total *(Confirmado)*
- **Dónde:** `05_Combate.md` §3 (línea 38): *"sumar su valor de daño directamente al resultado de la tirada de ataque al impactar"*.
- **Qué ocurre en mesa:** Una tirada de ataque promedio da **`15`** (`5 + 3 + 7`). Sumar `DÑ` al resultado total produce **`19–25` de daño en un impacto normal** (sin crítico), provocando **one-shot universal** a cualquier `PJ` estándar (`VIT 25`) en el primer golpe. Incluso si solo se sumara el margen bruto sin dividir entre `2` para Éxitos, el daño por precisión se duplica.
- **Opciones de parche para el usuario:**
  - **Opción A (Recomendada):** Reescribir la Regla Opcional para que sume **`DÑ` + un bono fijo de `+2` (o `+0`)** al impactar, ignorando el cálculo de Éxitos y modificadores secundarios (`INI`, `PUN`).
  - **Opción B:** Aclarar explícitamente que se suma **`DÑ` + Éxitos** (solo ignorando `INI` y `PUN`, nunca sumando el total de la tirada de ataque).

### [CRÍTICO 2] Riesgo de *One-Shot* Mortal por Crítico Letal (`DÑ × 2 + Éxitos`) *(Confirmado)*
- **Dónde:** `05_Combate.md` §2 (Cálculo de Daño) en cruce con `Cap01` (`0 VIT` = muerte) y `Cap03` (Ventaja).
- **Qué ocurre en mesa:** Al sacar doble `6`, el atacante ya suma `12` en los dados (`+5` sobre la media), lo que infla automáticamente los **Éxitos** (`+2` a `+3` extra). Al multiplicar además `DÑ × 2`, un arma de `DÑ 10` inflige **`25` de daño Letal** (muerte instantánea de un `PJ` con `CON 5`). Con `1` Ventaja (*Apuntar*, flanqueo), esto ocurre el **`7.41 %`** de los ataques; con `2` Ventajas, el **`13.19 %`**.
- **Opciones de parche para el usuario:**
  - **Opción A (Recomendada):** Mantener el Crítico explosivo (`DÑ × 2` o `DÑ + 6` fijo), **pero fijar un tope orientativo de `DÑ` de armas estándar en `2–8`** (dejando `9–10+` solo para artillería/criaturas colosales) **y añadir un estado "Moribundo / Agonizando"** al llegar a `0 VIT` (salvación o estabilización antes de morir).
  - **Opción B:** Cambiar el Crítico en combate a **`DÑ + Éxitos + bono fijo` (ej. `+4` o `+6`, o ignorar Armadura)** en lugar de multiplicar `DÑ × 2`, evitando la doble escalada (doble `6` ya da Éxitos extra).

### [CRÍTICO 3] Escalado Roto y Bypass de Desventaja en `Fuego a Ráfagas (FR)` y `Fuego Automático (FA)` *(Confirmado)*
- **Dónde:** `05_Combate.md` §4 (Modos de disparo).
- **Qué ocurre en mesa (3 fallos simultáneos):**
  1. **Bypass de ataques repetidos (`FR`):** En `1` Acción otorga **`+1` PUN y `+1` DÑ** sin penalización de retroceso ni coste adicional de Acción. Siempre domina sobre `SA`.
  2. **Exploit de "Láser de Precisión" (`FA` sobre 1 blanco):** Si solo hay `1` enemigo en la zona y el arma dispara `15` balas, da **`+3` PUN y `+3` DÑ** (`+6/+6` con `CAD 30`) en `1` sola Acción. En `2d6`, `+3` a `+6` en Puntería rompe el techo matemático y regala Éxitos masivos.
  3. **Ambigüedad / Redondeo a `0` (`FA` sobre varios blancos):** Dividir `+1/+1` entre `3` blancos con redondeo hacia abajo (`Cap01`) da **`0`**, y no especifica si cada blanco recibe el `DÑ` completo del arma (lo que convertiría `FA` en un ataque de área de `30+` daño por `1` Acción).
- **Opciones de parche para el usuario:**
  - **Opción A (Recomendada):**
    - **`FR` (`1` Acción):** `3` balas sobre `1` objetivo; otorga **`+2` al Daño** (sin bono a Puntería) y genera **`1` Desventaja** al siguiente ataque del mismo turno por retroceso.
    - **`FA` (`2` Acciones):** Barre una zona; realiza **un ataque con `1` Desventaja** contra hasta `X` blancos en el cono (ej. `1` blanco por cada `5` balas gastadas) o impone fuego de supresión, **sin sumar bonos acumulativos a Puntería**.
  - **Opción B:** Limitar el bono máximo de `FA` a **`+2` DÑ** (nunca a Puntería) y exigir **`2` Acciones** tanto para `FR` como para `FA`.

### [ALTO 1] Regla Muerta: Esquivar Proyectiles (`INI +3`) *(Confirmado)*
- **Dónde:** `05_Combate.md` §1 (Esquivar un Ataque a Distancia).
- **Qué ocurre en mesa:** La Iniciativa usa `PER + Alerta` (`Cap04`) y los tiradores ya maximizan `PER`. Exigir `INI` del defensor `≥ INI del tirador + 3` hace que en práctica **nadie salvo otro tirador pueda esquivar disparos**. Sin reglas de penalización por cobertura (`-X` o Desventaja), el combate a distancia se vuelve daño ineludible.
- **Opciones de parche para el usuario:**
  - **Opción A (Recomendada):** Eliminar el requisito de `INI +3`. Permitir **Reacción de "Cubrirse / Cuerpo a Tierra" (`1` Acción)** con **`1` Desventaja** a la esquiva en campo abierto (o normal si hay cobertura a `1–2` casillas), y definir bonificadores de cobertura (`+2` / `+4` al `ND` o `1` Desventaja al atacante).
  - **Opción B:** Mantener la restricción solo para **armas de fuego modernas/avanzadas** (balas supersónicas imposibles de esquivar en campo abierto; solo te cubres), permitiendo esquiva normal (`AGI + Pelea`) contra arcos, ballestas y armas arrojadizas.

### [ALTO 2] `FUE` Sin Incentivo en Cuerpo a Cuerpo frente a `TEC` y `PER` *(Confirmado)*
- **Dónde:** `05_Combate.md` §2 (Pelea Fuerza Bruta vs. Ataque Técnico vs. Florituras).
- **Qué ocurre en mesa:** `FUE + Luchar` tiene una penalización explícita (*"no permite apuntar a una zona específica"*), mientras `TEC + Luchar` y `PER + Luchar` no tienen penalización y **`FUE` no añade daño extra**. Resultado: invertir en `FUE` para combatir es estrictamente inferior a invertir en `TEC` o `PER` (salvo para requisitos de armas pesadas aún no definidos). Además, la regla de *"apuntar a una zona"* no existe en el capítulo.
- **Opciones de parche para el usuario:**
  - **Opción A (Recomendada):** Dar a los ataques de **Fuerza Bruta (`FUE`)** un bono de **`+1` o `+2` al Daño** (o `floor(FUE / 3)` en armas cuerpo a cuerpo pesadas/contundentes) a cambio de no poder apuntar zonas ni hacer florituras/desarmes.
  - **Opción B:** Diferenciar por tipo de arma (armas pesadas/contundentes usan `FUE`; armas precisas/esgrima usan `TEC`), eliminando la restricción huérfana de "apuntar zonas" hasta que exista esa mecánica.

### [MEDIO 1] Espiral de Cansancio (`< 15 AGU`) y Riesgo de Inmunidad por `DC + Armadura` *(Sospecha fundada / Pendiente de tablas)*
- **Dónde:** `05_Combate.md` §2 en cruce con `Cap06` §4 (`< 15 AGU` = `-3` a todas las tiradas).
- **Qué ocurre en mesa:**
  1. Un `PJ` estándar (`AGU 30`) entra en **`-3` a todo** tras recibir `16` de daño no letal (`2–3` golpes medios), penalizando también su **Esquiva** y creando una espiral rápida hacia el K.O.
  2. Cuando se definan Armaduras y Escudos (`[POR DEFINIR]`), si `DC (4) + Armadura (4–6) = 8–10`, los ataques no letales ligeros/medios harán **`0` daño**.
- **Recomendación:** Al redactar el catálogo de Armaduras, fijar un **techo de Armadura (`1` a `5`)** y establecer una regla de **daño mínimo `1`** en todo impacto exitoso (o que el Crítico/Éxitos superen la reducción).

---

## 4. Resumen de Decisiones Pendientes para el Usuario
1. **Regla Simplificada:** ¿Opción A (`DÑ` + fijo, sin Éxitos) u Opción B (`DÑ + Éxitos`, solo sin `INI/PUN`)?
2. **Críticos y Muerte en `0 VIT`:** ¿Limitar escala de `DÑ` (`2–8`) + estado *Moribundo*, o cambiar Crítico a bono fijo (`+4/+6`) en vez de `DÑ × 2`?
3. **`FR` y `FA`:** ¿Ajustar `FR` (retroceso) y subir `FA` a `2` Acciones sin bono de Puntería (Opción A), o topar ambos en `2` Acciones (Opción B)?
4. **Esquivar proyectiles (`INI +3`):** ¿Reemplazar por Reacción de Cobertura + Desventaja en campo abierto (Opción A), o limitarlo solo a armas de fuego avanzadas (Opción B)?
5. **Rol de `FUE` en cuerpo a cuerpo:** ¿Bonificador de daño en Fuerza Bruta (Opción A), o asignar `FUE`/`TEC` por tipo de arma (Opción B)?

---

OTROS DEPARTAMENTOS:
- **[OBLIGATORIA] Dungy (Sistemas y Mecánicas):** Corregir la matemática de Críticos/escala de `DÑ`, `FR`/`FA`, regla `INI +3`, incentivo de `FUE` y techo de Armadura en `05_Combate.md` tras la decisión del usuario.
- **[OBLIGATORIA] Shespy (Edición y Estilo):** Reescribir la **Regla Opcional (Combate Simplificado)** y las definiciones de `FA` y *"apuntar a una zona específica"* para eliminar ambigüedades letales en mesa.

OBSERVACIONES TÉCNICAS:
- Propuesta generada como documento independiente tras la aprobación del traslado base de `05_Combate.md` a `Manual Core/`.
- Alineada con los hallazgos de `Propuesta/PROPUESTA_Cap04_Playtest_y_Ajustes_Equilibrio.md` (Defensa Pasiva `ND 12`, Turno 1 y ataques repetidos `2d6`).
- Pendiente de segunda ronda de playtest empírico en cuanto se publiquen los catálogos `[POR DEFINIR]` de Armas, Armaduras y Escudos.

[ESTADO: EN ESPERA]
