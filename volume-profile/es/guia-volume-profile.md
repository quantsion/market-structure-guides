# Volume Profile y Teoría del Mercado de Subastas: Guía Avanzada para Traders

> **Publicado por:** [Quantsion](https://quantsion.com/es/) · **Plataforma:** [Quantsion Terminal](https://quantsion.com/es/terminal.html)

## Introducción: ¿Qué es el Volume Profile y en qué se diferencia de los indicadores tradicionales?

Los indicadores técnicos clásicos y las barras verticales de volumen muestran cuánto volumen se negoció en un intervalo de tiempo determinado, pero no revelan en qué niveles de precio concretos el capital institucional acumuló posiciones o rechazó el precio. El **Volume Profile (Perfil de Volumen)** es un método de análisis estructural que representa el volumen negociado directamente sobre el eje de precios como un histograma horizontal en lugar del eje temporal.

Este enfoque se apoya en la **Teoría del Mercado de Subastas (Auction Market Theory — AMT)**. Los mercados financieros operan como una subasta bidireccional continua:

* **El precio anuncia la oportunidad:** Desciende para encontrar compradores y sube para atraer vendedores.
* **El tiempo regula la oportunidad:** El tiempo que el precio permanece en un nivel indica si el mercado acepta ese nivel como valor justo.
* **El volumen mide el éxito de la subasta:** Un volumen alto en un nivel de precio confirma participación institucional real de ambos lados, mientras que un volumen bajo demuestra que el precio atravesó la zona con rapidez sin establecer valor justo.

**Cambio de paradigma:** El Volume Profile no es una señal mecánica de compra/venta ni una línea estática de soporte/resistencia. Es un mapa estructural de evidencia que muestra dónde consensuó la subasta, dónde fue rechazado el precio y dónde se concentra la liquidez.

---

## Sección 1: Conceptos clave y anatomía del perfil

![Anatomía del Volume Profile](../../assets/volume-profile-anatomy.svg)

### 1. Niveles fundamentales

* **POC (Point of Control — Punto de Control):** El nivel de precio único con el mayor volumen negociado en el periodo seleccionado. Actúa como centro de gravedad del mercado. En mercados equilibrados (laterales), el precio tiende a gravitar de vuelta hacia el POC. No es un punto automático de entrada o toma de beneficios, sino la referencia de máximo consenso de liquidez.
* **Value Area (VA — Área de Valor):** El rango de precios que concentra aproximadamente el 70 % del volumen total negociado en el periodo (estadísticamente una desviación estándar). Representa la zona que la mayoría de participantes consideró valor justo.
* **VAH (Value Area High):** Límite superior del Área de Valor. No es un nivel automático de venta, sino un umbral de decisión donde se evalúa si el mercado acepta precios más altos.
* **VAL (Value Area Low):** Límite inferior del Área de Valor. No es un nivel automático de compra, sino un umbral de decisión donde se evalúa si el mercado acepta precios más bajos.

### 2. Nodos de volumen (Nodes)

* **HVN (High Volume Node — Nodo de Alto Volumen):** Protuberancias hacia afuera en el perfil donde se produjo un intenso intercambio bidireccional. Suelen corresponder a zonas donde los participantes institucionales construyen o distribuyen posiciones. Cuando el precio regresa a un HVN, el fuerte interés de ambos lados tiende a frenar el impulso y favorecer la consolidación.
* **LVN (Low Volume Node — Nodo de Bajo Volumen):** Hendiduras estrechas entre dos HVN con muy poco volumen negociado. Son zonas de rechazo que el mercado atravesó rápido sin acuerdo. Los LVN actúan como pasillos de baja resistencia: cuando el precio entra en un LVN, suele acelerar hacia el siguiente HVN.

### 3. Estructuras avanzadas del perfil (Perspectiva moderna de Order Flow)

* **nPOC (Naked / Virgin POC):** Puntos de Control de sesiones pasadas que el precio aún no ha vuelto a visitar en sesiones posteriores. Permanecen en la memoria del mercado como referencias abiertas de liquidez y suelen generar reacciones fuertes al primer toque.
* **Single Prints:** Corredores delgados de desequilibrio formados cuando un flujo de órdenes agresivo en un solo sentido impulsa el precio con rapidez dejando volumen mínimo. Al retroceder, el borde inicial de la zona suele producir una reacción firme.
* **Subasta terminada vs. inacabada (Finished vs. Unfinished Auction):** Si el volumen disminuye gradualmente en el extremo de un movimiento (taper), la subasta concluyó de forma natural y el precio fue rechazado. En cambio, si se forma un HVN abrupto en el máximo o mínimo (Poor High o Poor Low), suele quedar liquidez pendiente y aumenta la probabilidad de una nueva prueba posterior.
* **Formas de perfil (P, b, D y B):**
  * **Perfil en D:** POC centrado y distribución simétrica. Indica mercado equilibrado a la espera de dirección.
  * **Perfil en P:** Volumen concentrado en la parte superior y base estrecha. Suele reflejar cierres de cortos (short covering) o un impulso comprador construyendo nuevo valor arriba.
  * **Perfil en b:** Volumen concentrado en la parte inferior y techo estrecho. Suele reflejar liquidaciones de largos (long liquidation) o presión vendedora estableciendo nuevo valor abajo.
  * **Perfil en B:** Dos HVN diferenciados separados por un LVN claro en el mismo periodo. Característico de días tendenciales fuertes donde el mercado abandona un área de valor y construye una segunda distribución.

![Formas de Volume Profile: D, P, b y B](../../assets/volume-profile-shapes.svg)
*Firmas estructurales: D (equilibrio), P (valor superior), b (valor inferior) y B (doble distribución / migración de valor).*

---

## Sección 2: Ventanas de perfil y jerarquía temporal multidía

Un trader profesional no toma decisiones mirando una sola jornada aislada; analiza el mercado de arriba hacia abajo, desde la estructura semanal hasta el punto de decisión intradía:

| Ventana de perfil | Alcance | Propósito principal |
| :--- | :--- | :--- |
| **Perfil Compuesto de 7 días** | Últimos 7 días cerrados + hoy (en vivo) | Identificar zonas semanales de coste institucional, clústeres HVN principales y amplios vacíos LVN. |
| **Perfil Compuesto de 2 días** | Ayer + hoy (en vivo) | Comparar el área de valor de ayer con el volumen en vivo de hoy para ver si el valor se mantiene o migra. |
| **Perfil de Sesión (UTC / RTH)** | Un solo día de negociación (ej. UTC 00:00–24:00 o RTH EE. UU.) | Seguir el valor justo intradía, el balance comprador/vendedor, los límites VAH/VAL/POC y la rotación del día. |
| **Perfil en Desarrollo (Developing)** | POC y VA actualizados en tiempo real durante la sesión | Observar en vivo si el área de valor migra direccionalmente (día de tendencia) o rota en equilibrio. |

### ¿Qué significan los perfiles compuestos de 2 y 7 días y qué beneficio aportan?

![Perfil Compuesto Volume Profile de 7 y 2 días](../../assets/volume-profile-7d-composite.svg)
*Perfiles diarios de los últimos 7 días cerrados, ventana de 2 días (ayer + hoy) y cuota de volumen en vivo de hoy destacada dentro del perfil compuesto de 7 días.*

Un perfil de una sola sesión únicamente muestra lo que ocurre hoy. Para saber si un nivel tiene peso real, es imprescindible **comparar hoy con los días anteriores**:

* **¿Qué aporta el Perfil de 2 días (Ayer + Hoy)?**
  Integra el perfil cerrado de ayer con la actividad en vivo de hoy en una sola vista compuesta, permitiendo además la comparación diaria lado a lado. En segundos responde a la pregunta clave: **«¿Está hoy atrapado dentro del valor de ayer o construyendo un nuevo valor fuera?»**
  * Si ambas áreas de valor se solapan, el mercado está en equilibrio y predominan las rotaciones desde los extremos hacia el POC.
  * Si el volumen en vivo de hoy se concentra por encima del VAH de ayer o por debajo de su VAL, la migración de valor (inicio de tendencia) resulta visible de inmediato.
* **¿Qué aporta el Perfil de 7 días (Últimos 7 días cerrados + Hoy)?**
  Filtra el ruido de una sola sesión y muestra el mapa semanal real del volumen institucional. Al distinguirse la cuota de volumen en vivo de hoy respecto al acumulado de los 7 días previos, el trader separa con claridad un retorno al equilibrio semanal de una ruptura genuina fuera de un HVN semanal.
  * Si un rally intradía fuerte choca directamente contra un gran HVN de 7 días, el riesgo de trampa de ruptura se detecta antes.
  * Si el precio entra en un vacío LVN de 7 días, puede anticiparse un desplazamiento acelerado hacia el siguiente HVN semanal.

---

## Sección 3: Dinámica de mercado — Aceptación (Acceptance) y Rechazo (Rejection)

La habilidad más importante al leer Volume Profile es interpretar qué hace el precio al llegar a un nivel estructural clave como VAH o VAL. El mismo nivel puede derivar en dos desenlaces opuestos:

### 1. Escenario de Rechazo (Rejection)

* El precio supera el VAH pero no logra mantener tiempo ni construir volumen relevante por encima.
* En el flujo de órdenes (Order Flow), las compras agresivas se frenan, los vendedores pasivos absorben el movimiento y el precio regresa bajo el VAH al Área de Valor previa.
* **Resultado:** La ruptura ha fracasado. El mercado rechaza precios más altos y aumenta la probabilidad de rotación primero hacia el POC y después hacia el límite opuesto (VAL).

### 2. Escenario de Aceptación (Acceptance)

* El precio supera el VAH y se sostiene por encima en los retrocesos.
* Se genera intercambio bidireccional activo en los nuevos precios, comienza a formarse un nuevo HVN y el Developing POC se desplaza al alza.
* **Resultado:** El mercado acepta precios más altos como valor justo. El antiguo VAH pasa a ser la base de la nueva área de valor y favorece la continuidad hacia el siguiente HVN macro o un nPOC sin tocar.

---

## Sección 4: Marco profesional de lectura en 5 pasos

Antes de evaluar cualquier escenario, aplique esta jerarquía de cinco pasos:

1. **Contexto (Context):** ¿Está el mercado en equilibrio (Balance) o en desequilibrio/tendencia (Imbalance)? ¿Abrió la sesión dentro del Área de Valor de ayer o de los últimos 2–7 días, fuera o dentro de un vacío LVN? En equilibrio priorice regresos al POC; en desequilibrio, continuidad en dirección a la ruptura.
2. **Valor (Value):** ¿Dónde aceptó el mercado negociación más recientemente? Ubique los principales clústeres HVN y POC en los perfiles de 7 días, 2 días y de sesión.
3. **Ubicación (Location):** ¿En qué zona estructural cobra sentido la siguiente interacción? Trace límites VAH/VAL previos, hendiduras LVN multidía, niveles nPOC vírgenes y confluencias con VWAP. Evite actuar en medio de la nada; espere a que el precio alcance zonas de decisión.
4. **Reacción y confirmación por flujo de órdenes:** Nunca confíe en órdenes límite a ciegas en un nivel. Observe el gráfico Footprint, Delta, Cumulative Volume Delta (CVD) y el libro de órdenes (DOM). Verifique si existe absorción, divergencia de delta o desequilibrio agresivo (imbalance) que confirme la reacción.
5. **Ejecución y gestión del riesgo:** Actúe solo cuando la reacción esté confirmada; espere si la estructura sigue difusa; descarte si no hay confirmación. Defina el punto de invalidación antes de cualquier decisión.

---

## Sección 5: Escenarios estructurales (Playbook) y gestión del riesgo

### Escenario 1: Ruptura fallida y retorno al valor (Mean Reversion)

* **Condición de mercado:** Mercado equilibrado (lateral) o apertura cerca del Área de Valor del día previo.
* **Detonante:** El precio excede el VAH (o cae bajo el VAL) sin lograr construir volumen y reingresa en el Área de Valor.
* **Zona de confirmación:** En el primer retroceso hacia el borde LVN más cercano del perfil de sesión o de 2 días tras el reingreso, observar flujo de órdenes agresivo contrario en Footprint y Delta.
* **Invalidación (lógica de stop-loss):** Situada varios ticks más allá de la mecha de ruptura fallida o de la zona de absorción agresiva.
* **Objetivos estructurales:** Primera referencia en el POC del Área de Valor actual; segunda referencia en el límite opuesto (VAL tras rechazo desde VAH).

### Escenario 2: Desequilibrio y migración de valor (Continuación de tendencia)

* **Condición de mercado:** El precio se desprende con impulso firme de un HVN y muestra aceptación por encima del VAH (o por debajo del VAL).
* **Detonante:** El tramo de ruptura deja un bolsillo LVN claro y el precio corrige hacia ese LVN.
* **Zona de confirmación:** Cuando el precio toca el LVN alineado con la dirección del VWAP, buscar defensa agresiva compradora (o vendedora) confirmada por el flujo de órdenes.
* **Invalidación (lógica de stop-loss):** Situada fuera de la estructura HVN previa inmediatamente detrás del LVN.
* **Objetivos estructurales:** Continuación a través del corredor LVN abierto hacia el siguiente HVN multidía (2d/7d) o un nPOC sin probar.

### Reglas críticas de gestión del riesgo y 5 errores a evitar

* **Ubicación del stop:** Nunca coloque un stop en mitad de un LVN — son zonas recorridas con rapidez y propensas a barridos. Sitúe la invalidación detrás de un HVN estructural o un extremo claro de rechazo.
* **Operar en mitad del POC:** El POC es una zona de equilibrio y disputa, no una señal direccional. Entrar en pleno POC exige un stop amplio y deteriora la relación riesgo-beneficio.
* **Perseguir rupturas dentro de un HVN:** Esperar rupturas limpias dentro de un HVN denso produce ruido lateral y salidas repetidas. Los HVN suelen ser zonas objetivo; los LVN son zonas estructurales de reacción.
* **Ignorar el contexto:** Ir a ciegas contra el VAH en un día de tendencia fuerte es uno de los errores más costosos. Distinga siempre primero aceptación frente a rechazo.
* **Confiar solo en los niveles:** Los niveles del Volume Profile son únicamente el mapa; lo que valida la decisión es siempre la reacción viva del flujo de órdenes en el nivel.

---

## Volume Profile en Quantsion Terminal

En la vista **LEVELS** de [Quantsion Terminal](https://quantsion.com/es/terminal.html), los perfiles de volumen de sesión única (`UTC` y `RTH`) junto con los perfiles compuestos de **2 días** (ayer + hoy) y **7 días** (últimos 7 días cerrados + hoy) se siguen en vivo con `vPOC`, `vVAH`, `vVAL`, `HVN/LVN`, desglose de volumen agresivo de compra/venta y `VWAP`.

> **Aviso legal:** Esta guía tiene fines exclusivamente educativos e informativos y no constituye asesoramiento financiero, recomendación de inversión ni servicio de señales. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/es/)
