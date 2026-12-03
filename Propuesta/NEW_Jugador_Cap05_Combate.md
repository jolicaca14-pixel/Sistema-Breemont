TITULO: [TIPO: NEW]_Jugador_Cap05_Combate.md
CLASIFICACIÓN: [clasificacion: SISTEMAS_MECANICAS]
DESTINO_CORE: Manual Core/01_Libro_del_Jugador/05_Combate.md
AUTOR: Dungy (reglas aportadas por el usuario)

CONTENIDO DEL DOCUMENTO:
# Capítulo 5: Combate

## 1. Ataque a Distancia
Para realizar un ataque a distancia, el atacante tira **`2d6` + `Percepción (PER)` + la Habilidad correspondiente** según el tipo de arma:
- **Armas arrojadizas, ligeras o arcos y flechas:** `PER + Puntería`.
- **Armas con gatillo (ballestas, pistolas o armamento avanzado):** `PER + Disparo`.
- **Armamento pesado o emplazado (en monturas, vehículos o posiciones fijas):** `PER + Artillería`.

### Esquivar un Ataque a Distancia
- Un personaje **no puede intentar esquivar** un ataque a distancia a menos que su **Iniciativa** supere la del atacante por **al menos `3` puntos**.
- Si cumple este requisito y dispone de una Acción para usar como **Reacción**, puede ejecutar la tirada de esquiva correspondiente.

## 2. Ataque Cuerpo a Cuerpo y Defensas
- **Florituras con arma blanca:** Para ejecutar un ataque ágil y preciso con arma blanca, intentar un bloqueo o realizar un desarme, tira **`PER + Luchar`** o **`PER + Mano Torpe`**, según corresponda.
- **Desplazarse o Esquivar:**
  - *Superar o esquivar un obstáculo:* Tira **`AGI + Atletismo`** contra **`ND 15`** por defecto *(o el `ND` que determine el **Maestro de Calabozo** según el obstáculo)*.
  - *Esquivar un ataque rival:* Tira **`AGI + Pelea`** en tirada enfrentada (**`VS`**) contra la tirada de ataque del oponente.
- **Condición de entorno (nadar o escalar):** Cualquier acción de combate o esquiva realizada mientras el personaje está **nadando o escalando** sufre **`1` Desventaja** *(añade `1d6` negro según el Capítulo 3)*.
- **Defensa Mental:** Para resistir miedo, hipnosis, manipulación mental o lectura de pensamientos, tira **`VOL + Coraje`** enfrentada (`VS`) contra la tirada del atacante. Para presiones o distracciones menos extremas se emplea la habilidad **`Concentración`** (`VOL + Concentración` o `INT + Concentración`).
- **Pelea Cuerpo a Cuerpo (Fuerza Bruta):** Para un ataque violento usando únicamente fuerza bruta, tira **`FUE + Pelea`** (desarmado) o **`FUE + Luchar`** (si empuñas un arma). *Restricción:* Este tipo de ataque **no permite apuntar a una zona específica del cuerpo**.
- **Ataque Técnico (Cuerpo a Cuerpo):** Para golpes precisos, artes marciales o esgrima técnica, tira **`TEC + Pelea`** (desarmado) o **`TEC + Luchar`** (armado).
- **`[POR DEFINIR]` Bloqueos con escudo:** Reglas específicas de parada/escudo.
- **Cálculo de Daño:** El daño final que recibe el objetivo tras un impacto se calcula así:
  > **`Daño Final = Daño del arma (DÑ) + Éxitos - Defensa del objetivo (DC) - Armadura - Escudo`**
  *(En un **Crítico [doble `6`]**, se aplica el **doble del daño base del arma**: `(DÑ × 2) + Éxitos - Defensa - Armadura - Escudo`.)*
  - Si el ataque tiene la etiqueta **`Letal`**, ignora la **`DC`** del objetivo (se resta directo de **`VIT`** tras descontar Armadura/Escudo aplicables).
  - Si el ataque **no** tiene la etiqueta **`Letal`**, se aplica la **`DC`** junto con Armadura y Escudo, y el daño resultante se descuenta de **`AGU`**.
  - **Definición de Armadura:** Se entiende como **Armadura** cualquier elemento —equipado o natural— que proteja frente al daño (como un peto, cota, escudo, el caparazón de una tortuga o un exoesqueleto/coraza rúnica). *(Valores concretos de armaduras y escudos: `[POR DEFINIR]`.)*

## 3. Armas y Estadísticas Comunes
Se considera **arma** cualquier objeto (espadas, hachas, ballestas, armas improvisadas) o capacidad propia (garras, colmillos, técnicas marciales o conjuros ofensivos) capaz de causar daño.

### Estadísticas presentes en todas las armas
- **Iniciativa (`INI`):** Modificador que aporta el arma a la Iniciativa al comenzar una escena.
- **Coste (`PG`):** Valor de referencia del arma expresado en `PG`, adaptable a las distintas monedas de Breemont.
- **Daño (`DÑ`):** Daño estándar del arma; se suma a los **Éxitos** de la tirada de ataque al impactar.
- **Puntería (`PUN`):** Modificador (positivo o negativo) que aplica el arma a la tirada de ataque mientras se empuña.
- **Regla Opcional (Combate Simplificado):** Si el grupo prefiere mayor agilidad, puede ignorar los modificadores secundarios del arma (`INI`, `PUN`, etc.) y limitarse a **sumar su valor de daño directamente al resultado de la tirada de ataque** al impactar.

## 4. Cobertura y Daño a Objetos (`PDE`)
Los **Puntos de Daño Estructural (`PDE`)** cumplen el papel de la `VIT` para objetos, mecanismos y estructuras inanimadas.

- **Fortaleza (Resistencia):** Equivale a la `CON` en objetos inanimados y a `FUE`/`CON` en máquinas o vehículos.
  - *Valores orientativos de Fortaleza:* Maleza (`1 m`), cristal o cerradura (`1`); muro de madera o verja metálica (`2–3`); roca (`1 m`), puerta metálica o muro (`6`); muralla o muro de piedra/cemento (`10`); árbol o carruaje (`18`); transporte pesado (`30`); puerta de fortaleza (`40`).
- **Cálculo de `PDE`:** **`Fortaleza × multiplicador`** según el estilo de escena (`×1` muy destructible; **`×2`** estándar para tono heroico; `×5` para vehículos o estructuras emblemáticas muy resistentes).
- **Daño a objetos:** Se calcula igual que el daño a un ser vivo, descontando la **Fortaleza / Resistencia** del material, con la dificultad que fije el **Maestro de Calabozo** según el sentido común.

### Estadísticas específicas de armas a distancia
- **Alcance (`AL`):** Distancia máxima efectiva del arma expresada en metros (referencia orientativa).
- **Cargador (`C`):** Cantidad de proyectiles o cargas que almacena antes de requerir recarga.
- **Cadencia (`CAD`):** Límite máximo de proyectiles que el arma puede disparar en un mismo turno.
- **Modos de disparo (`MOD`):** Definen cómo se consume la cadencia (nunca puede superarse la `CAD` del arma ni gastando varias acciones):
  - *Tiro a tiro (`TT`):* `1` disparo por acción; exige recargar o accionar el mecanismo tras cada tiro.
  - *Semiautomático (`SA`):* `1` disparo por acción; permite disparar varias veces en el turno usando múltiples acciones (hasta el límite de `CAD`).
  - *Fuego a ráfagas (`FR`):* Ráfaga de `3` disparos sobre un único objetivo con **`+1` a Puntería y `+1` al Daño**.
  - *Fuego automático (`FA`):* Barre una zona en `1` sola acción consumiendo parte o toda la `CAD`; otorga **`+1` a Puntería y `+1` al Daño por cada `5` disparos** (o fracción superior a `2`), repartidos a partes iguales entre los blancos en la zona.
- **Tamaño (`TAM`):** Guía orientativa de porte: **Pequeño (`P`)**, **Mediano (`M`)**, **Grande (`G`)** y **Muy Grande (`MG`)**.
- **Recarga (`R`):** Número de proyectiles que se recargan en un turno *(si no se indica cifra, recarga completa en `1` turno)*. En armas de energía o arcanas con carga ilimitada *(opcional)*, indica el tiempo de enfriamiento tras agotar su cadencia.

---

OTROS DEPARTAMENTOS:
- **[OBLIGATORIA] Dungy (Sistemas y Mecánicas):** Completar ataque cuerpo a cuerpo, reacciones defensivas y fórmula de daño letal/no letal.
- **[SUGERIDA] Jugy (Playtesting):** Validar el tiempo de combate y el balance entre `VIT`/`AGU`/`DC` frente al daño de armas.
- **[SUGERIDA] Shespy (Edición y Estilo):** Revisión final antes de promover a `Manual Core/`.

OBSERVACIONES TÉCNICAS:
- Capítulo 5 del **Libro del Jugador** (`Manual Core/01_Libro_del_Jugador/05_Combate.md`).
- Umbral de ventaja de Iniciativa para esquivar proyectiles fijado en **`3` puntos** por indicación del usuario.

[ESTADO: EN ESPERA]
