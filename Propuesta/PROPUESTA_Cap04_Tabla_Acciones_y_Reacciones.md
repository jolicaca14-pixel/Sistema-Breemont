TITULO: [TIPO: PROPUESTA]_Cap04_Tabla_Acciones_y_Reacciones.md
CLASIFICACIÓN: [clasificacion: SISTEMAS_MECANICAS]
OBJETIVO_CORE: Manual Core/01_Libro_del_Jugador/04_Turnos_y_Acciones.md
SECCION_AFECTADA: ## Puntos por Definir [POR DEFINIR] (reemplaza el marcador y añade Tabla de Costes y Catálogo de Reacciones)
AUTOR: Dungy (Diseñador de Sistemas y Mecánicas Senior)

CONTENIDO DEL DOCUMENTO:
# Propuesta de Expansión para Cap04: Tabla de Costes (`0/1/2/3`) y Catálogo de Reacciones

> Reemplaza la sección `## Puntos por Definir [POR DEFINIR]` de `Manual Core/01_Libro_del_Jugador/04_Turnos_y_Acciones.md` sin duplicar las fórmulas de ataque, modos de disparo ni daño del Capítulo 5.

## 1. Tabla de Costes en Acciones (`0`, `1`, `2` y `3` Acciones)

| Coste | Categoría | Acciones comunes de combate y exploración |
| :--- | :--- | :--- |
| **`0`** | **Libre** *(límite razonable del MC)* | Decir una frase breve, soltar un objeto, dejarse caer al suelo (`Tumbado`). |
| **`1`** | **Estándar** | • **Desplazarse:** Recorrer hasta tu velocidad base (`AGI` casillas + modificadores).<br>• **Atacar:** Un ataque cuerpo a cuerpo o a distancia *(ver Cap. 5; cada ataque adicional en el mismo turno suma `+1` Desventaja)*.<br>• **Interactuar / Objeto:** Desenvainar/guardar arma, abrir/cerrar puerta, beber poción, recoger un objeto, activar un mecanismo simple.<br>• **Posición:** Levantarse del suelo o adoptar cobertura adyacente.<br>• **Habilidad / Rasgo rápido:** Observar (`PER + Alerta`), intimidar/persuadir brevemente, primeros auxilios básicos o activar un Trasfondo estándar.<br>• **Apuntar / Preparar postura:** Otorga **`1` Ventaja** a tu siguiente ataque en el mismo turno *(no acumulable)*.<br>• **Recarga rápida:** Recargar armas ágiles o accionar mecanismo `TT` *(según `R` en Cap. 5)*. |
| **`2`** | **Compleja** | • **Retirada táctica:** Moverte hasta tu velocidad base **sin provocar** *Intercepción / Oportunidad* de enemigos adyacentes.<br>• **Ayudar / Asistir:** Dar cobertura activa, estabilizar a un aliado caído o asistir una tarea compleja otorgando **`1` Ventaja** a un aliado.<br>• **Maniobra / Técnica mayor:** Habilidades, conjuros o técnicas que indiquen coste `2`. |
| **`3`** | **Turno Completo** | • **Recarga pesada:** Recarga completa de armas pesadas/emplazadas (`R` = `1` turno completo en Cap. 5).<br>• **Tirada Sostenida bajo presión:** Realizar un intento de prueba prolongada en combate (forzar cerradura compleja, descifrar glifo, reparar mecanismo).<br>• **Ritual / Conjuro mayor:** Acciones excepcionales que indiquen coste `3`. |

> *Nota táctica:* No se incluye una acción de "Defensa Total" en turno propio porque, al recargar al final del turno, **no gastar Acciones en tu turno** ya te deja las `3` Acciones intactas para Reacciones.

---

## 2. Catálogo de Reacciones Estándar (`1` Acción por defecto)
- **Reglas base:** Se declaran fuera de tu turno ante un disparador consumiendo **`1` Acción** de tu reserva disponible. Solo puede declararse **1 Reacción defensiva por ataque o efecto recibido**. Si llegas a `0` Acciones, no puedes declarar más Reacciones hasta recargar al final de tu próximo turno. *(Recordatorio Cap. 3: tras una Pifia sufres `1` Desventaja en Reacciones hasta el final de tu próximo turno.)*

| Reacción | Coste | Disparador | Resolución (alineada a Cap. 5) |
| :--- | :---: | :--- | :--- |
| **Esquiva Activa** | `1` | Eres objetivo de un ataque cuerpo a cuerpo, un peligro/obstáculo, o un ataque a distancia **solo si tu Iniciativa supera la del atacante por ≥ `3` puntos** *(Cap. 5)*. | Tirada enfrentada (`VS`) de **`AGI + Pelea`** contra el ataque rival, o **`AGI + Atletismo` vs `ND 15`** *(o `ND` del MC)* para obstáculos. Sufre `1` Desventaja nadando/escalando. |
| **Bloqueo / Parada** | `1` | Eres objetivo de un ataque cuerpo a cuerpo *(o proyectil con escudo, sujeto a cierre en Cap. 5)*. | • *Con arma blanca (Parada/Floritura):* **`PER + Luchar`** (o `PER + Mano Torpe`) `VS` ataque rival para anular el golpe *(Cap. 5)*.<br>• *Con escudo:* Reducción pasiva siempre activa + `1` Acción para parada `VS` o duplicar mitigación *(sujeto a cierre en Cap. 5)*. |
| **Intercepción / Oportunidad** | `1` | Un enemigo adyacente sale de tu alcance sin usar *Retirada táctica* (`2` Acciones) o ejecuta una acción vulnerable a quemarropa (recarga pesada, disparo en melé, ritual). | Ejecutas `1` ataque cuerpo a cuerpo inmediato *(sin penalización acumulada de tu turno propio)*. |
| **Defensa Mental** | `1` | Sufres miedo, hipnosis, manipulación mental o intrusión psíquica. | Tirada enfrentada (`VS`) de **`VOL + Coraje`** *(o `VOL/INT + Concentración` ante presiones menores)* contra la tirada del atacante *(Cap. 5)*. |
| **Cubrir Aliado** | `1` | Un aliado adyacente (`≤ 1` casilla) recibe un ataque físico. | Te interpones y recibes el impacto en su lugar *(aplicas tu `DC`/Armadura/Escudo, sin añadir otra Reacción defensiva)*. |
| **Interrupción Contextual** | `1` | Un rival realiza una acción evidente que puedes cortar en el acto (cerrar una puerta antes de que cruce, disparar a alguien que se asoma, atrapar un objeto). | Tirada enfrentada o contra `ND` fijado por el MC *(reemplaza una regla separada de "Preparar Acción")*. |

---

## 3. Opciones Pendientes de Confirmación por el Usuario
1. **Iniciativa:** ¿Valor fijo **`PER + Alerta + INI` del arma** *(recomendada)* o con `+ 2d6`?
2. **Movimiento:** ¿Confirmar **`AGI` casillas/Acción (`1` casilla = `1 m`)** + modificadores, y terreno difícil = coste doble?
3. **Defensa Mental con `0` Acciones:** ¿Gratis con `1` Desventaja si estás en `0` Acciones *(recomendada)*, o siempre cuesta `1` Acción?

---

OTROS DEPARTAMENTOS:
- **[OBLIGATORIA] Jugy (Playtesting):** Validar en conjunto con `PROPUESTA_Cap04_Playtest_y_Ajustes_Equilibrio.md`.
- **[SUGERIDA] Shespy (Edición y Estilo):** Pulido final al integrarse en `04_Turnos_y_Acciones.md`.

OBSERVACIONES TÉCNICAS:
- Extraída como propuesta independiente por instrucción directa del usuario tras aprobar la base de `04_Turnos_y_Acciones.md`.

[ESTADO: EN ESPERA]
