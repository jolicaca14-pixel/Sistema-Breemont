# Capítulo 1: Atributos

## Definición Base
Los **Atributos** son los números fundamentales que definen el estado físico y mental del personaje, determinando sus capacidades principales dentro del juego.

- **Regla de escala:** Sistema ascendente (*a mayor número, mejor desempeño* en las acciones ligadas a ese atributo).
- **Regla general de redondeo:** Todos los redondeos del sistema se realizan **hacia abajo**.
- **Valores iniciales y tope en creación:**
  - Todos los **Atributos Primarios comienzan en `5`**.
  - Para mejorar un atributo es necesario **mover puntos entre ellos en proporción `1:1`** (restar `1` de un atributo para sumar `1` a otro).
  - Ningún **Atributo Primario** puede superar **`8`** en creación *(los niveles `9–10` y superiores se alcanzan mediante progresión en partida)*; ningún **Atributo Primario** de un personaje jugador (`PJ`) puede quedar por debajo de **`1`**.
  - **Equivalencia con Puntos de Generación (`PG`):** Cada **`1` punto de Atributo Primario equivale a `5 PG` de forma bidireccional** en creación de personaje:
    - Subir **`+1`** a un Atributo Primario *(desde `5` hasta el tope de `8` en creación)* cuesta **`5 PG`**.
    - Bajar **`-1`** a un Atributo Primario *(desde `5` hasta el mínimo de `1`)* otorga **`+5 PG`** adicionales.
    *(El intercambio `1:1` entre dos atributos sigue siendo neutro: `+5 PG - 5 PG = 0 PG`.)*

### Escala de Niveles de Atributo
- **`0` o menos:** Ausencia total del atributo; impide realizar acciones asociadas (inaccesible para un `PJ`).
- **`1`:** Torpeza extrema; falla automáticamente cualquier tirada asociada de **Número de Dificultad (`ND`) 12 o superior** *(anula el resultado aunque la suma con Habilidad y dados alcance el `ND`)*.
- **`2`:** Muy limitado; falla automáticamente cualquier tirada asociada de **`ND` 18 o superior** *(anula el resultado aunque la suma con Habilidad y dados alcance el `ND`)*.
- **`3`:** Por debajo de la media; presenta carencias claras, pero puede desenvolverse en lo básico.
- **`4–5`:** Promedio ordinario de un habitante común de Breemont (y base inicial de un `PJ` en **`5`**).
- **`6`:** Aventurero competente (un paso por encima del promedio inicial).
- **`7–8`:** Élite natural entrenada (atletas, eruditos, veteranos; tope máximo en creación de `PJ`).
- **`9–10`:** Cúspide del potencial mortal natural (alcanzable mediante evolución en partida).
- **`11–15`:** Rango sobrenatural o épico (criaturas poderosas y héroes avanzados).
- **`16–19`:** Mítico o legendario; figuras de leyenda, grandes campeones y monstruos colosales.
- **`20+`:** Entidades cósmicas, avatares y seres divinos.

## Estructura de Atributos
Los **Atributos** del personaje se dividen en dos categorías:

### 1. Atributos Primarios
1. **Fuerza (`FUE`):** Potencia muscular del personaje; rige los ataques de fuerza bruta y toda tirada ligada al poderío físico (cargar peso, empujar, derribar, forcejear). Un valor de `0` corresponde a entidades sin cuerpo físico (como espíritus incorpóreos).
2. **Agilidad (`AGI`):** Velocidad de reacción, reflejos, coordinación corporal y movilidad (como **esquivar**). Un valor de `0` implica incapacidad total de movimiento propio.
3. **Constitución (`CON`):** Resistencia física, vigor orgánico y sustancia vital. Es indispensable tener al menos `1` para existir como ser con sustancia; un valor de `0` equivale a la inexistencia material.
4. **Técnica (`TEC`):** Destreza marcial (manejo de armas precisas), precisión manual y uso de herramientas y artefactos. Un valor de `0` imposibilita operar objetos; las bestias salvajes suelen tener valores mínimos aquí.
5. **Inteligencia (`INT`):** Razonamiento, memoria y capacidad de aprendizaje. Un valor de `0` implica ausencia total de actividad cognitiva o incapacidad para procesar órdenes básicas.
6. **Presencia (`PRE`):** Magnetismo personal, porte, liderazgo, intimidación y trato social. Un valor de `0` impide sostener interacciones sociales o comunicarse de forma efectiva.
7. **Voluntad (`VOL`):** Temple, determinación, entereza mental y canalización mágica. Un valor de `0` es propio de autómatas o criaturas carentes de iniciativa propia (como constructos o no-muertos descerebrados que solo obedecen instrucciones).

### 2. Atributos Secundarios
Son parámetros variables durante la partida que se calculan mediante fórmulas sencillas a partir de los **Atributos Primarios**.

- **Vitalidad (`VIT`):** Reserva de puntos de vida frente a **ataques letales** (como cortes, quemaduras o disparos). Este daño reduce directamente la `VIT` y, si llega a `0`, el personaje muere.
  - *Fórmula inicial:* `CON × 5` *(escala por nivel de progresión según el capítulo de avance)*.
- **Aguante (`AGU`):** Reserva paralela de puntos de vida que se afecta únicamente con **ataques no letales** (golpes contundentes, aturdimiento, fatiga física). Si llega a `0`, **el personaje cae inconsciente**.
  - *Fórmula inicial:* `(VOL + CON) × 3` *(escala por nivel de progresión según el capítulo de avance)*.
- **Defensa Contundente (`DC`):** Reductor de daño natural (`CON / 2`, redondeado hacia abajo) que mitiga **todo daño que no tenga la etiqueta `Letal`** (es decir, el daño que afecta a `AGU`). Los ataques con etiqueta `Letal` ignoran esta defensa y golpean directamente a la `VIT`.
- **Percepción (`PER`):** Agudeza de los sentidos (vista, oído, olfato), detección de emboscadas y trampas, y **puntería con armas a distancia** (actúa como atributo base al tirar Habilidades como `Alerta`, `Puntería` y `Disparo` del Capítulo 2).
  - *Fórmula:* `(INT + AGI) - 6` *(más bonificador de especie, si aplica; puede resultar en `0` o valores negativos si el personaje es muy despistado o torpe)*. Con valores base (`5 + 5 - 6`), un `PJ` estándar parte en `PER 4`.
