TITULO: [TIPO: NEW]_Maestro_Cap03_Creacion_de_Trasfondos.md
CLASIFICACIÓN: [clasificacion: SISTEMAS_MECANICAS]
DESTINO_CORE: Manual Core/02_Libro_del_Maestro_de_Calabozo/03_Creacion_de_Trasfondos.md
AUTOR: Dungy (reglas aportadas por el usuario)

CONTENIDO DEL DOCUMENTO:
# Capítulo 3: Creación de Nuevos Trasfondos

Este sistema permite al **Maestro de Calabozo** diseñar prácticamente cualquier elemento equilibrado para **MBP: Breemont**: desde ventajas, desventajas o nuevas habilidades hasta armas, hechizos, mejoras de vehículos o poderes singulares, respondiendo **9 puntos clave**.

## Los 9 Puntos de Diseño *(completos)*

### 1. ¿Qué quiero crear?
Define con total claridad el concepto del trasfondo: si se trata de una **ventaja**, una **desventaja**, una **facultad sobrenatural** o una **nueva habilidad**.

### 2. ¿Cuántos puntos me dará? (**Valor**)
Se denomina **valor** a la cantidad de puntos que suma o resta el trasfondo cuando entra en juego:
- *Ejemplo positivo:* Un estilo de combate que otorga `+2` en `Pelea` tiene un **valor de `+2`**.
- *Ejemplo negativo:* Una secuela física que impone `-3` en `Agilidad (AGI)` tiene un **valor de `-3`**.
- Si combina beneficios y penalizaciones simultáneos, el **valor** es la diferencia neta entre ambos.
- Si no admite un valor numérico directo *(como el poder de atravesar paredes)*, tómese como **`1`**.

### 3. ¿Qué importancia tiene? (**Importancia**)
La **importancia** mide cuán trascendental resulta ese trasfondo a lo largo de la campaña y asigna un **Múltiplo**. Un mismo rasgo o poder puede tener distinta importancia según el tono de la región o partida *(por ejemplo, técnicas marciales exóticas pueden ser comunes en un entorno heroico de fantasía, pero de importancia severa en un entorno más terrenal)*.

| Importancia | Múltiplo | Ejemplos orientativos en Breemont |
| :--- | :---: | :--- |
| **Normal** | `×1` | Mejora en habilidades ordinarias (saltar, pilotar); efecto menor en combate (`-1` en habilidad); desventaja superable con `ND 18`. |
| **Moderada** | `×2` o `×3` | Visión en la oscuridad, contactos en el bajo mundo, mejora de daño o armadura, sentido animal agudo; desventaja superable con `ND 21`. |
| **Interesante** | `×4` | Rasgos muy notables dentro de lo verosímil (respaldo de un gran gremio o casa de Olimpia); desventaja superable con `ND 25+`. |
| **Alta** | `×5` | Facultades especiales (talentos, magia), mejora directa en Atributos Primarios; efectos extremos que ponen al `PJ` en gran peligro. |
| **Severa** | `×10` o `×15` | Rasgos extraordinarios y muy raros (inmortalidad en tono épico, ser incansable, debilidad fatal); desventaja mortal superable desde `ND 40`. |
| **Muy alta** | `×20` o `×25` | Elementos capaces de desequilibrar la partida (ej. inmortalidad absoluta en un entorno terrenal). |
| **Excesiva** | `×30`, `×40` o `×50` | Facultades extremas (intangibilidad total, inmunidad absoluta al daño físico). |

### 4. ¿Irá por niveles?
El valor de un trasfondo puede diseñarse en **un solo nivel** o dividirse en **múltiples niveles** progresivos, de modo que sus beneficios o penalizaciones aumenten conforme se adquieren niveles (como encapsular varios trasfondos relacionados bajo uno solo).

| Ejemplo | Por niveles | Sin nivel (único) |
| :--- | :--- | :--- |
| **Incapacidad social** | Nivel 1: `PRE -1`; Nivel 2: `VOL -1` | `-1` en `Presencia (PRE)` y `Voluntad (VOL)` al escogerlo |

### 5. ¿Cuántas veces puedo usarlo? (**Frecuencia**)
La **frecuencia** indica cuántas veces entra en juego el trasfondo durante una partida y define su múltiplo correspondiente:

| Frecuencia | Múltiplo | Descripción |
| :--- | :---: | :--- |
| **Continua** | `×1` | Rasgo fijo y constante; puede activarse o aplicarse en cada escena. |
| **Frecuente** | `×0.7` | Se utiliza varias veces por partida, aunque no de manera permanente. |
| **Forzosa** | `×0.5` | Funciona como una habilidad: cada uso suma su nivel a un Atributo más `2d6` contra un `ND` fijados por el Maestro de Calabozo. |
| **Ocasional** | `×0.3` | Aproximadamente `2` o `3` veces por partida, o una vez cada varias horas de juego. |
| **Infrecuente** | `×0.25` | Cada uso exige una tirada cuyos Atributos, Habilidades y `ND` determina el Maestro de Calabozo. |
| **Rara** | `×0.1` | Como máximo, puede usarse una sola vez por partida. |

### 6. ¿Es un trasfondo pasivo, activo o de efecto?
Define cómo interviene mecánicamente el trasfondo en la mesa:
- **Pasivo:** No se activa a voluntad del jugador, sino cuando lo marca su **frecuencia** *(ej.: una desventaja física como estar tuerto aplica siempre; tener un enemigo declarado entra en escena cuando lo disponga el Maestro de Calabozo)*.
- **Activo (Habilidad):** Se suma a un **Atributo** y `2d6` para igualar o superar un `ND` *(ej.: una facultad ígnea que se suma a `PER` para proyectar llamas)*.
- **De Efecto:** Produce su efecto concreto únicamente si antes se tiene éxito en una tirada determinada *(ej.: un arma que causa daño al acertar con `Disparo`, conjuros específicos, garras o técnicas marciales)*.
- *Criterio de elección (Habilidad vs. Efecto):* Cuando un juego tiene **pocos poderes con muchos usos**, conviene diseñarlos como **Habilidad** *(ej.: `VOL + Telepatía` vs. `VOL + Coraje`)*; cuando tiene **muchos poderes específicos**, conviene diseñarlos como **Efecto** *(ej.: `VOL + Coraje` contra `VOL + Coraje`)* .

### 7. ¿Cuánto cuesta? (**Cálculo en `PG`**)
Para obtener el coste en Puntos de Generación (`PG`) se aplica la siguiente fórmula:
> **`Coste en PG = Valor × Frecuencia × Importancia`** *(redondeado hacia abajo según la regla general del sistema)*

- Si el trasfondo aún resulta incompleto, se le añade un efecto especial adicional (ver punto 8).
- **Resultado negativo:** Indica que el trasfondo **otorga `PG`** en lugar de consumirlos (es decir, funciona como una **Desventaja**).

### 8. ¿Produce algún efecto especial?
Al trasfondo se le pueden añadir modificadores especiales sumando (o restando) puntos a su **Valor**:

- **Acumular:** Suma **`+5`** al Valor por cada turno adicional de carga; cada turno extra vuelve a sumar el daño del trasfondo.
- **Alterar:** Suma **`+1`** al Valor por cada punto extra en Resistencia, Daño o Habilidad (**`+5`** si altera un **Atributo**).
- **Alcance y Área de efecto:** **`+1`** al Valor por nivel de Alcance y **`+2`** por nivel de Área. Cada nivel duplica la medida (`2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4100...`; `+1`/`+2` = `×2`). Dentro del alcance efectivo no se aplican penalizaciones por distancia.
- **Anulación de energía:** **`+1`** al Valor. Mitiga daño de un tipo concreto de energía igual a `nivel × 2` *(útil para crear objetos ignífugos, invisibles, etc.)*.
- **Ataques múltiples:** Suma **`+3`** al Valor por cada proyectil adicional o acción simultánea.
- **Daño, Puntería o Iniciativa:** **`+1`** al Valor por cada `+1` de Daño o Puntería, o por cada `+2` niveles de Iniciativa.
- **Daño cortante o perforante grave:** Suma **`+15`** al Valor *(si el daño supera `CON × 2`, provoca amputación o perforación)*.
- **Dirigir:** **`+5`** al Valor por cada turno que se mantenga guiando mentalmente un proyectil (obliga al objetivo a esquivar cada turno mientras dure).
- **Drenar:** **`+1`** al Valor por nivel. Absorbe `1` punto de daño de una energía o sustancia y lo convierte en **`AGU`** (permite acumular hasta `5` puntos extra de `AGU` por punto de Valor).
- **Invocar:** **`+1`** al Valor por cada `5` puntos totales de Atributos o Habilidades de la criatura invocada (multiplicado por el número de criaturas); si invoca un objeto, `+1` por cada punto de daño o resistencia. El Valor nunca es menor al rasgo más alto de la invocación, y ningún rasgo invocado puede superar el Atributo/Habilidad principal del invocador.
- **Manipular:** **`+1`** al Valor por nivel. Crea estructuras estáticas (`1 m³` por nivel o Éxito hasta nivel `10`; desde nivel `10`, `3 m³` por nivel) usando `VOL` o `TEC`. Cada estructura posee `1` de Armadura y `5 PDE` por nivel, y permite combinar energías (ej. frío + aire = niebla).
- **Maniobras:** Suma **`+2`** al Valor por asociar una maniobra especial de combate (presas, agarres, ataques aéreos), asumiendo sus penalizaciones.
- **Proyectar:** **`+1`** al Valor por nivel. Canaliza energía por contacto (`+1` daño por nivel; combinable con *Alcance* para rayo o *Área* para aura), cambios de estado (usando reglas de sustancias nocivas o tirada enfrentada) o curación (`VIT`/`AGU`).
- **Tiempo (Preparación y Duración):**

| Situación | Modificador al Valor |
| :--- | :---: |
| Tarda `X` turnos en prepararse (inmóvil concentrándose; incompatible con *Acumular*) | **`-X`** |
| Actúa de inmediato; el efecto dura `1` turno por Éxito | **`+0`** |
| El efecto dura una única escena | **`+5`** |
| El efecto dura `1` hora por Éxito o Nivel (`N`) | **`+5 × N`** |
| El efecto dura `1` semana por Éxito o Nivel (`N`) | **`+10 × N`** |
| El efecto dura `1` mes por Éxito o Nivel (`N`) | **`+20 × N`** |
| El efecto causado es permanente | **`+50`** |

### 9. El consumo de Aguante (`AGU`)
- Todo trasfondo que implique una acción agotadora *(poderes, magia, técnicas de combate, etc.)* consume **`AGU`** igual a su **coste en `PG` de creación**.
- Si el trasfondo es una **Habilidad**, consume tanto **`AGU`** como el nivel del **Atributo** empleado en la tirada.
- **Uso moderado opcional:** El jugador puede elegir activar el trasfondo a un **nivel inferior** para gastar menos `AGU` *(ej.: usar un trasfondo a nivel `3` en lugar de `6` para consumir solo `3` puntos de `AGU`)*.

## Ejemplos Prácticos de Cálculo
1. **Amuleto / Anillo protector (`+2` en Armadura):** Valor `2` × Frecuencia `1` × Importancia `2` = **`4 PG`**.
2. **Buceador (`+2` Nadar, `+1` Atletismo):** Valor `3` × Frecuencia `1` × Importancia `1` = **`3 PG`**.
3. **Cojo (`-2` en tiradas de movimiento):** Valor `-2` × Frecuencia `1` × Importancia `1` = **`-2 PG`** *(otorga `+2 PG` extras)*.
4. **Gran salto (`256 m` de un impulso sin tirada):** Valor `8` (`2^8 = 256`) × Frecuencia `0.25` × Importancia `1` = **`2 PG`**.
5. **Artista marcial (`+2` en Pelea y `+2` en Atletismo):** Valor `4` × Frecuencia `1` × Importancia `1` = **`4 PG`**.
6. **Pandilla (`1` aliado matón por nivel):** Valor `1` × Frecuencia `1` × Importancia `2` = **`2 PG` por nivel**.
7. **Intangible (no puede ser tocado por nada físico ni tocarlo):** Valor `1` × Frecuencia `1` × Importancia `25` = **`25 PG`**.
8. **Mente limitada (`-2` en `INT`):** Valor `-2` × Frecuencia `1` × Importancia `5` = **`-10 PG`** *(otorga `+10 PG` extras)*.
9. **Soberbio (`VOL -2` al obedecer órdenes):** Valor `-2` × Frecuencia `1` × Importancia `3` = **`-6 PG`** *(otorga `+6 PG` extras)*.
10. **Crear clon ilusorio (`CON = 10`):** Valor `10` (por el rasgo más alto de la invocación) × Frecuencia `0.5` × Importancia `2` = **`10 PG`**.
11. **Estilo marcial por niveles (*Estilo Nakuru*, `3` técnicas):**
    - *Nivel 1 — Salto mejorado (`+12` Atletismo al saltar):* Valor `12` × Frecuencia `0.25` × Importancia `1` = **`3 PG`**.
    - *Nivel 2 — Golpe craneal (maniobra `2` + daño `5` + puntería `4` = Valor `11`):* `11 × 0.5 × 1` = **`5 PG`** *(redondeado hacia abajo; daño base `4 × 2 = 8` por impacto a la cabeza)*.
    - *Nivel 3 — Patada doble (`+5` daño + `6` por dos acciones = Valor `11`):* `11 × 0.5 × 1` = **`5 PG`**.
12. **Sable Víbora (arma mágica, `8 m` de alcance y `+2` a `FUE`):** Valor `3` (`2^3 = 8`) + `10` (`+2 FUE × 5`) = **`13`**; `13 × 1 × 2` = **`26 PG`**.
13. **Sable Víbora (como conjuro):** Mismo Valor `13`, con Frecuencia `0.25` e Importancia `1`: `13 × 0.25 × 1` = **`3 PG`** *(redondeado hacia abajo; `ND` del conjuro: `15 + 3 = 18`)*.
14. **Discos cortantes múltiples (`3` proyectiles, `10` daño, `64 m`, daño cortante, `2` turnos de control):** Valor `9` (`3` proyectiles) + `10` (daño) + `6` (`2^6 = 64 m`) + `15` (cortante) + `10` (`2` turnos dirigir) = **`40`** *(según desglose base)*; `40 × 0.5 × 1` = **`20 PG`**. *(Nota: ajustando la suma directa de componentes `9+10+6+15+10` daría `50` → `25 PG`.)*
15. **Combo de la serpiente (`4` golpes múltiples, `+4` daño, daño cortante):** Valor `15` (cortante) + `12` (`4` golpes) + `4` (daño) = **`31`**; `31 × 0.5 × 1` = **`15 PG`** *(redondeado hacia abajo)*.
16. **Explosión luminosa (`16 m²` de área, `10` de daño a débiles a la luz / ceguera nivel `10` al resto):** Valor `10` (daño) + `8` (área `16 m²`) = **`18`**; `18 × 0.5 × 1` = **`9 PG`**.
17. **Bola de energía (`+6` daño inicial, `128 m` alcance, `4` turnos de acumulación, drena `10 AGU` por asalto, `128 m²` de área):** Valor `6 + 7 + (4×5) + 10 + 14` = **`57`** *(o `58` según ajuste)*; `× 0.5 × 1` = **`28–29 PG`**.
18. **Rodillazo ígneo (maniobra `+2` + proyectar fuego `+5` + daño extra `+2`):** Valor **`9`**; `9 × 0.5 × 1` = **`4 PG`** *(daño `3` físico + `5` por fuego)*.
19. **Invocar sombra (`INT 5, AGI 10, FUE 0, TEC 5, PRE 5, PER 5, Sigilo 10`):** `(5+10+0+5+5+5+10)/5 = 8`, pero como su rasgo más alto (`AGI` / `Sigilo`) es **`10`**, el Valor queda en **`10`**; `10 × 0.5 × 2` = **`10 PG`**.
20. **Estilo de esgrima con florete (paquete completo sin dividir en niveles):**
    - *Mejora de `+2` en `Atletismo`:* `2 × 0.5 × 1` = **`1 PG`**.
    - *Desarme mejorado* (maniobra `2` + mejora `+5` + anular penalización de apuntar a una mano `4` = Valor `11`): `11 × 0.5 × 1` = **`5 PG`**.
    - *Ataque doble* (`2` movimientos simultáneos = Valor `6`): `6 × 0.5 × 1` = **`3 PG`**.
    - **Coste total:** `1 + 5 + 3` = **`9 PG`**.

## Consejos Finales para el Maestro de Calabozo
- **Flexibilidad creativa:** Estas reglas permiten diseñar casi cualquier concepto; puedes autorizar que los `PJ` creen sus propias técnicas secretas o escuelas de combate.
- **Equilibrio más allá del combate:** Si quieres evitar abusos puramente ofensivos, plantea desafíos de investigación, sigilo, supervivencia o diplomacia donde brillen las técnicas no letales y de utilidad.
- **Vigilancia de balance:** Aplica la **Regla de la X (`5`)** con firmeza y diálogo para frenar combinaciones capaces de romper la partida.
- **Investigación y conjuros:** El tiempo y coste para desarrollar una técnica pueden regirse por reglas de investigación arcana; al crear un **conjuro**, su coste en `PG` determina su nivel, y las variantes que exigen turnos de concentración funcionan como **rituales**.
- **Mejora con experiencia (`PX`) y prótesis rúnicas:** Si permites adquirir o mejorar poderes con `PX`, su coste en `PX` es idéntico al coste inicial en `PG`. Las mejoras arcanomecánicas o implantes se diseñan igual, pudiendo vincularles desventajas (como pérdida de sensibilidad o carga física).

## Trasfondos Compuestos y con Requisitos
- **Trasfondos Compuestos (Razas, Profesiones y Arquetipos):** Agrupan varios trasfondos distintos en un solo paquete *(muy útiles para diseñar especies animales de Breemont, profesiones, órdenes o rasgos complejos)*. Su coste total en `PG` es la **suma de los `PG` de todos los trasfondos positivos incluidos menos los `PG` de los trasfondos negativos incluidos**.
  - *Ejemplo de profesión:* **Mercenario** (`Luchar +3 [3 PG]`, `Atletismo +3 [3 PG]`, `Coraje +3 [3 PG]`, `Puntería +3 [3 PG]`) = **`12 PG`**.
  - *Ejemplo mixto (con negativo):* **Erudito Sombrío** (`Magia +1 [5 PG]`, `PRE -1 [-5 PG]`, `Ocultismo +3 [3 PG]`, `Hechicería +3 [3 PG]`) = **`6 PG`**.
- **Trasfondos con Requisitos:** Se pueden exigir trasfondos previos o niveles mínimos de habilidad para desbloquear trasfondos avanzados, creando árboles de progresión *(ej.: acceder a un rango de la Inquisición de Olimpia o a una orden arcana tras cumplir un nivel mínimo de `Ocultismo` o una profesión previa)*.

---

OTROS DEPARTAMENTOS:
- **[SUGERIDA] Dungy (Sistemas y Mecánicas):** Validar ejemplos de trasfondos pasivos y poderes de Breemont creados con estas 8 reglas.
- **[SUGERIDA] Shespy (Edición y Estilo):** Revisión final antes de promover a `Manual Core/`.

OBSERVACIONES TÉCNICAS:
- Capítulo 3 del **Libro del Maestro de Calabozo** (`Manual Core/02_Libro_del_Maestro_de_Calabozo/03_Creacion_de_Trasfondos.md`).
- Adaptado íntegramente a *MBP: Breemont* (`AGI`, `PRE`, `TEC`, `VOL`, `AGU`, `VIT`, `PDE`, `Maestro de Calabozo`); las 8 preguntas quedaron completas.

[ESTADO: EN ESPERA]
