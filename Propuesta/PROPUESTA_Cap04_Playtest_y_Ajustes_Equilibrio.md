TITULO: [TIPO: PROPUESTA]_Cap04_Playtest_y_Ajustes_Equilibrio.md
CLASIFICACIÓN: [clasificacion: SISTEMAS_MECANICAS]
OBJETIVO_CORE: Manual Core/01_Libro_del_Jugador/04_Turnos_y_Acciones.md
SECCION_AFECTADA: ## Economía de 3 Acciones (Iniciativa estilo Nimble en Turno 1, Defensa Pasiva ante patrones enemigos y Reacciones)
AUTOR: Jugy (Playtester y QA de Mesa)

CONTENIDO DEL DOCUMENTO:
# Propuesta de Playtest y Ajustes de Equilibrio para Cap04 (Revisión 2: Arquitectura estilo Nimble)

> *"La arquitectura estilo Nimble arregla de raíz el caos del Turno 1 y el 3v1 genérico; ahora el único peligro real en mesa es trasplantar umbrales de `1d20` a una campana de `2d6` sin recalibrarlos."* — Jugy

---

## 1. Marco Oficial Confirmado (Re-evaluación)
Esta segunda revisión valida el combate de **Breemont** bajo las reglas confirmadas por el autor:
1. **Iniciativa estilo Nimble:** Siempre inicia el grupo de `PJ` (salvo sorpresa). La tirada de Iniciativa (`2d6 + PER + Alerta`) decide cuántas Acciones tiene cada `PJ` en el **Turno 1**: `≤ 9` (`1` Acción), `10–19` (`2` Acciones), `≥ 20` (`3` Acciones).
2. **Recarga al final del turno:** Al terminar su turno, cada `PJ` recarga a **`3` Acciones** (disponibles para Reacciones y su Turno 2).
3. **Enemigos con patrones preprogramados (AI de monstruos):** Los enemigos no usan economía simétrica de `3` Acciones, sino rutinas propias de ficha (p. ej., *moverse + atacar*, *especial + retirarse*, o `3+` ataques en jefes).
4. **Reacciones estilo Nimble (`1` Acción):** **Intercepción** (`1` Acción) y **Ataque de Oportunidad** (`1` Acción).

---

## 2. Hallazgos Actualizados (Priorizados)

### [RESUELTO + AUDITORÍA CRÍTICA] Turno 1 e Iniciativa estilo Nimble en `2d6`
- **Veredicto sobre la Paradoja del Turno 1:** **Resuelta de raíz.** Al iniciar siempre los `PJ` con `1–3` Acciones según su Iniciativa y recargar a `3` al cerrar su turno, desaparece el "doble turno encubierto" y todos llegan protegidos a la primera ronda enemiga.
- **Auditoría matemática (`1d20` vs. `2d6`):** Nimble original usa `1d20` (plano, `1–20`), pero Breemont usa `2d6 + PER + Alerta` (campana estrecha, media `7`). Con `PER = (INT + AGI) - 6` y `Alerta` base `3`, estos son los resultados exactos para 3 perfiles en creación:

| Perfil `PJ` (`PER + Alerta`) | Rango `2d6 + Bono` | Con `≤ 9 / 10–19 / ≥ 20` *(actual)* | Con `≤ 11 / 12–16 / ≥ 17` *(recalibrado `2d6`)* |
| :--- | :---: | :---: | :---: |
| **Bajo (`+5`)** *(p. ej. `PER 2 + Alerta 3`)* | `7–17` *(media `12`)* | `16.67 %` / `83.33 %` / **`0.00 %`** | `41.67 %` / `55.56 %` / `2.78 %` |
| **Estándar (`+7`)** *(`PER 4 + Alerta 3`)* | `9–19` *(media `14`)* | `2.78 %` / **`97.22 %`** / **`0.00 %`** | **`16.67 %` / `66.67 %` / `16.67 %`** |
| **Especialista (`+10`)** *(`PER 6 + Alerta 4`)* | `12–22` *(media `17`)* | `0.00 %` / `83.33 %` / **`16.67 %`** | `0.00 %` / `41.67 %` / **`58.33 %`** |

- **Diagnóstico en mesa:** Con `≤ 9 / 10–19 / ≥ 20`, un `PJ` estándar (`+7`) saca `2` Acciones el **`97.22 %`** de las veces y **nunca** llega a `3` Acciones sin Fortuna o regla de Crítico; la tirada pierde emoción para el grupo medio.
- **Opciones para decisión del usuario:**
  - **Opción A (Mantener `≤ 9 / 10–19 / ≥ 20`):** Convierte arrancar con `3` Acciones en un premio raro exclusivo de especialistas en `PER/Alerta` (o de gastar Fortuna / sacar Doble `6`). *Riesgo:* la tirada de Iniciativa casi siempre da `2` para el resto del grupo.
  - **Opción B (Recalibrar a `≤ 11 / 12–16 / ≥ 17`, Recomendada):** Ajusta los cortes a la campana `2d6` (simétrica para el `PJ` estándar en `16.67 % / 66.67 % / 16.67 %`) y hace que invertir en `PER/Alerta` se note de inmediato (`58.33 %` de arrancar con `3` Acciones).

---

### [ALTO 1] Enemigos Preprogramados + Necesidad de Defensa Pasiva
- **Qué cambia en el `3v1`:** Los patrones preprogramados eliminan el problema de "`3` esbirros = `9` acciones genéricas". Ahora el **Maestro de Calabozo** controla la presión por diseño de ficha (p. ej., esbirros con `1` ataque simple y jefes con rutinas telegrafiadas).
- **¿Sigue haciendo falta Defensa Pasiva? Sí (o definir explícitamente su reemplazo):**
  - En Nimble original no hay tirada de ataque (los golpes impactan siempre y reaccionar mitiga daño), mientras que en Breemont los ataques usan `Atributo + Habilidad + 2d6 ≥ ND` con Grados de Éxito que suman daño.
  - **Riesgo residual (Jefes con `3+` ataques):** Si un `PJ` decide *no* gastar Reacción y no existe Defensa Pasiva (o si los ataques enemigos impactan automáticamente), frente a un jefe con `3+` ataques el tanque se verá obligado a quemar sus `3` Reacciones y llegará a su turno en **`0` Acciones** (*stunlock* de jefe).
- **Opciones para decisión del usuario:**
  - **Opción 1 (Defensa Pasiva fija, Recomendada para `2d6`):** Si el `PJ` no gasta Reacción, el enemigo tira contra un **`ND` pasivo** (p. ej. **`ND 12`** base o **`8 + AGI`**), permitiendo al `PJ` asumir ataques menores con su armadura y guardar Acciones.
  - **Opción 2 (Impacto automático estilo Nimble puro):** Si el `PJ` no gasta Reacción en Esquivar/Intercepción, el ataque enemigo impacta directo (daño base de ficha, mitigado por armadura/escudo), reservando las Reacciones para golpes letales o ataques de jefe.

---

### [RESUELTO + REGLA FINA] Reacciones estilo Nimble (`Intercepción` y `Oportunidad` = `1` Acción)
- **Veredicto:** Cierran el **Kiting Infinito** y crean sinergia real de primera línea (tanques protegiendo aliados y castigando enemigos que rompen el contacto).
- **3 reglas finas mínimas para evitar discusiones en mesa:**
  1. **Límite por disparador:** Máximo **`1` Reacción por personaje ante un mismo disparador/ataque** (evita apilar reacciones del mismo `PJ` en un solo evento).
  2. **Resolución de *Intercepción* (`1` Acción):** Definir si el interceptor **recibe el daño en lugar del aliado** aplicando su propia Armadura/Reducción (estilo Nimble rápido) o si **interpone su propia Defensa/Esquiva** contra el ataque.
  3. **Cruce con patrones enemigos de *ataca + se aleja*:** Aclarar que el **Ataque de Oportunidad (`1` Acción)** se dispara al salir del alcance cuerpo a cuerpo salvo que la ficha del monstruo indique explícitamente *Retirada / Sin Oportunidad* (escurridizo).

---

### [MEDIO 1] Validación Vigente: Ataques Repetidos (`2d6` conservar 2 peores) y Cruces Cap05
- **Ataques repetidos (sin cambios):** `1.er` ataque media `7.00` (Pifia `2.78 %`) | `2.º` ataque media `5.54` (Pifia `7.41 %`) | `3.er` ataque media `4.66` (Pifia `13.19 %`). El **3.er ataque** sigue siendo un freno excelente; para evitar spam del `2.º`, conviene mantener opciones útiles de `1` Acción (*Apuntar*, *Ayudar*, *Evaluar*).
- **Cruces pendientes con `Cap05_Combate.md`:** La regla `+3` de Iniciativa para esquivar proyectiles (ahora obsoleta si la Iniciativa ya no es un orden enfrentado entre bandos) y el bypass de **`Fuego a Ráfagas (FR)` / `Fuego Automático (FA)`** sobre la penalización de ataques repetidos.

---

## 3. Nota de Impacto en Otras Propuestas *(solo aviso, sin editar otros archivos)*
La adopción oficial de la arquitectura estilo Nimble requerirá sincronizar posteriormente:
- `Propuesta/PROPUESTA_Cap04_Tabla_Acciones_y_Reacciones.md` (alinear Iniciativa de Turno 1, coste de `1` Acción para *Intercepción* y *Oportunidad*, y reglas finas de disparador).
- `Propuesta/PROPUESTA_Cap05_*` (retirar/adaptar la regla `+3` de Iniciativa para proyectiles, definir Defensa Pasiva vs. impacto automático y revisar `FR`/`FA`).
- **Fichas del Bestiario** (migrar monstruos y jefes a **patrones preprogramados** con etiquetas claras de movimiento/ataques y si provocan o evitan *Oportunidad*).

---

OTROS DEPARTAMENTOS:
- **[OBLIGATORIA] Dungy (Sistemas y Mecánicas):** Redactar la regla definitiva en `04_Turnos_y_Acciones.md` una vez que el usuario elija umbrales de Turno 1 (`Opción A` vs. `Opción B`), Defensa Pasiva (`Opción 1` vs. `Opción 2`) y resolución exacta de *Intercepción*.
- **[SUGERIDA] Shespy (Edición y Estilo):** Pulido final al integrarse en `Manual Core/`.

OBSERVACIONES TÉCNICAS:
- Revisión 2 realizada tras la confirmación oficial del usuario sobre economía de acciones, Iniciativa de Turno 1, patrones enemigos y Reacciones estilo Nimble.

[ESTADO: EN ESPERA]
