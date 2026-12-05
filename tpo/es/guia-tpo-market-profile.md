# TPO (Time Price Opportunity) y Market Profile: Guía Avanzada para Traders

> **Publicado por:** [Quantsion](https://quantsion.com/es/) · **Plataforma:** [Quantsion Terminal](https://quantsion.com/es/terminal.html)

## Introducción: ¿Qué es el TPO (Market Profile) y en qué se diferencia del Volume Profile?

Desarrollado originalmente por J. Peter Steidlmayer para el Chicago Board of Trade (CBOT) y modernizado por James Dalton, el **Market Profile (Perfil de Mercado)** organiza la información del mercado mediante bloques de letras llamados **TPO (Time Price Opportunity)** en lugar de limitarse a velas tradicionales.

Apoyado en la **Teoría del Mercado de Subastas (Auction Market Theory — AMT)**, el TPO mide cuánto **tiempo** permanece el mercado en cada nivel de precio. Para comprender el movimiento del capital institucional, **TPO** y **Volume Profile (VP)** actúan como dos herramientas complementarias:

* **TPO (Análisis basado en tiempo):** Mide si el mercado acepta un nivel de precio como valor justo mediante el factor tiempo. Cuanto más tiempo pasa el precio en un nivel, mayor es la aceptación temporal.
* **Volume Profile (Análisis basado en volumen):** Mide el intercambio real de capital (volumen negociado) en ese mismo nivel de precio.
* **Regla de sinergia:** El TPO narra la historia del tiempo y traza límites estructurales, mientras el Volume Profile confirma la huella del dinero y la convicción institucional.

**Cambio de paradigma:** Las letras TPO no son un indicador mecánico de compra/venta; constituyen un mapa vivo de la subasta que muestra el equilibrio de poder entre participantes intradía de corto plazo y capital institucional de marcos mayores (Other Timeframe — OTF).

---

## Sección 1: Conceptos clave y anatomía del perfil TPO

![Anatomía del TPO (Market Profile)](../../assets/tpo-anatomy.svg)

### 1. Bloques básicos y niveles fundamentales

* **Bloques TPO (Letras):** La jornada se divide en bloques fijos de tiempo, cada uno representado por una letra (`A`, `B`, `C`, `D`…). En cada precio visitado durante un periodo se registra la letra correspondiente. En sesiones tradicionales (como `RTH` de EE. UU.) se utilizan bloques de **30 minutos**, mientras que en mercados 24/7 suelen emplearse bloques de **60 minutos (1 hora)** sobre la sesión completa `UTC` de 24 horas para agrupar todo el día en un único perfil continuo por letras.
* **Initial Balance (IB — Equilibrio Inicial):** Rango máximo-mínimo formado durante la primera hora tras la apertura de la sesión (`IB High` e `IB Low`). Sirve como referencia estructural del día — zona de control intradía — mientras que las rupturas más allá de IB (y extensiones `IB±½`, `IB±1`) señalan iniciativa institucional (OTF).
* **TPO POC (`tPOC` — Time Point of Control):** Nivel de precio con mayor cantidad de letras/bloques TPO durante la sesión, donde el precio pasó más tiempo. Es el centro de gravedad temporal del mercado.
* **TPO Value Area (VA — Área de Valor):** Rango de precios que concentra alrededor del 70 % de todos los bloques TPO de la sesión, reflejando el equilibrio temporal considerado justo.
* **TPO VAH y VAL (`tVAH` / `tVAL`):** Límites superior e inferior del Área de Valor TPO. No son líneas automáticas de giro, sino umbrales de decisión donde se evalúa si el mercado acepta precios fuera del valor actual.

### 2. Estructuras avanzadas de TPO (Conceptos modernos de Market Profile)

* **Single Prints (`SP` — Impresiones Únicas):** Tramos verticales delgados compuestos por una sola columna de periodo. Muestran que el precio atravesó esa zona muy rápido bajo control agresivo de un solo lado. Al retroceder, el borde inicial de los Single Prints suele actuar como zona firme de reacción estructural.
* **Buying Tail y Selling Tail (Colas de compra y venta):** Extremos alargados en la base (`Buying Tail`) o en el techo (`Selling Tail`) del perfil formados por al menos dos filas TPO individuales. Demuestran rechazo enérgico del precio (`Excess`) y defensa agresiva de la contraparte.
* **Excess vs. Poor High / Poor Low (`PH` / `PL`):**
  * **Excess (Extremo completado):** Cola (`Tail`) definida en el máximo o mínimo, señal de que la subasta concluyó de forma saludable en esa dirección.
  * **Poor High / Poor Low (Extremo inacabado):** Ausencia de cola en el techo o suelo del perfil, con dos o más periodos alineados en el mismo precio extremo. Indica una subasta inconclusa con liquidez pendiente y mayor probabilidad de una prueba posterior (reparación).
* **dPOC (Developing TPO POC):** Ruta escalonada que muestra cómo se desplaza el `tPOC` tras cada periodo cerrado. Revela en vivo si la aceptación temporal permanece anclada o migra direccionalmente.
* **Rotation Factor (`RF` — Factor de Rotación):** Indicador numérico direccional que puntúa si cada periodo TPO consecutivo marca máximos/mínimos más altos (`+1`) o más bajos (`-1`) frente al periodo previo. Un `RF` claramente positivo indica control comprador sostenido en el tiempo; uno muy negativo refleja control vendedor.
* **Ledges (Repisas / Escalones):** Alineaciones horizontales marcadas en el centro o bordes del perfil donde varios periodos se detienen exactamente en el mismo precio. Reflejan acumulación de órdenes de corto plazo; su ruptura suele desatar impulso rápido.
* **Virgin (Naked) TPO POC y Virgin Value Area:** Niveles `tPOC` o `tVAH/tVAL` de sesiones pasadas aún sin visitar en jornadas posteriores — referencias abiertas de liquidez y zonas relevantes de primer toque.

### 3. ¿Qué significan los perfiles TPO compuestos de 2 y 7 días y qué beneficio aportan?

![Perfil Compuesto TPO de 7 y 2 días](../../assets/tpo-7d-composite.svg)
*Columnas TPO diarias de los últimos 7 días cerrados, ventana de 2 días (ayer + hoy) y cuota temporal en vivo de hoy dentro del TPO compuesto de 7 días.*

Un perfil TPO diario aislado únicamente muestra la distribución temporal de hoy. Para leer bien el contexto hace falta **comparar la aceptación temporal de hoy con los días anteriores**:

* **¿Qué aporta el TPO de 2 días (Ayer + Hoy)?**
  Une la estructura TPO cerrada de ayer con los bloques en vivo de hoy en un solo perfil compuesto, permitiendo además comparar ambos días en columnas paralelas. Responde de inmediato: **«¿Está hoy pasando tiempo dentro del valor de ayer (`pVAH–pVAL`) o construyendo un nuevo equilibrio temporal fuera?»**
  * Si ambas áreas de valor se solapan, predomina el equilibrio temporal y el `tPOC` combinado de 2 días actúa como imán principal.
  * Si los bloques en vivo de hoy se acumulan por encima o por debajo del valor de ayer, la migración de valor se distingue temprano.
* **¿Qué aporta el TPO de 7 días (Últimos 7 días cerrados + Hoy)?**
  Filtra picos aislados de una sola sesión y revela en qué franja de precios permaneció realmente más tiempo el mercado durante la última semana (`tPOC`, `tVAH`, `tVAL` semanales). Como la cuota temporal en vivo de hoy se distingue por color del acumulado de 7 días, el trader separa al instante una vuelta al equilibrio semanal de una ruptura real de estructura.

---

## Sección 2: Participantes del mercado y tipos de día (Day Types)

![Tipos de día Market Profile](../../assets/tpo-day-types.svg)
*Normal Day, Normal Variation, Trend Day y Double Distribution según la amplitud del Initial Balance (IB) y la extensión OTF.*

El objetivo principal del análisis TPO es detectar temprano en la sesión quién controla el mercado:

* **Participantes Day Timeframe (Corto plazo):** Operan dentro del valor justo (`IB`), venden cerca de `tVAH`, compran cerca de `tVAL` y mantienen el equilibrio.
* **Participantes Other Timeframe (OTF — Institucional / Largo plazo):** Consideran barato o caro el valor actual, rompen los límites de `IB` con órdenes de iniciativa e impulsan tendencias.

| Tipo de día (Day Type) | Estructura del Initial Balance (IB) | Aspecto del perfil y dinámica | Enfoque estratégico |
| :--- | :--- | :--- | :--- |
| **Normal Day** | Se forma una IB muy amplia temprano. | El precio permanece todo el día dentro de la IB y dibuja un perfil simétrico en D en el centro. | Reversión a la media desde extremos IB (`tVAH`/`tVAL`) hacia `tPOC`. |
| **Normal Variation Day** | IB de amplitud moderada. | Más avanzada la sesión entra el OTF, rompe la IB en una dirección y extiende cerca de 1× su rango. | Continuidad de tendencia en retrocesos hacia `Single Prints` o el borde IB roto. |
| **Trend Day** | IB muy estrecha. | Dominio OTF unidireccional desde la apertura; cada periodo marca nuevos extremos con múltiples Single Prints y perfil largo y estrecho. | Evitar contratendencia; acompañar solo retrocesos a favor del impulso. |
| **Double Distribution Trend Day** | IB estrecha/moderada con primera área de valor. | Impulso a mitad de sesión dejando Single Prints y creando una segunda área de valor (estructura en B). | Continuidad en dirección de la ruptura desde el borde de los Single Prints centrales. |
| **Neutral Day** | IB estrecha o moderada. | El precio rompe tanto `IB High` como `IB Low` (extensión bilateral) y cierra cerca del centro o de un extremo. | Señal de indecisión o posible giro; observar hacia qué extremo cierra. |
| **Non-Trend Day** | IB muy estrecha y comprimida. | Baja participación (habitual antes de FOMC, CPI u otros datos clave); desplazamiento lateral angosto. | Esperar al margen la expansión tras la publicación. |

---

## Sección 3: Tipos de apertura (Opening Types) y pistas tempranas

Los primeros 30–60 minutos aportan las señales estructurales más claras sobre el tipo de día en desarrollo:

1. **Open-Drive (OD):** El precio parte con fuerza desde la apertura en un solo sentido sin volver a probar el precio de apertura. Máxima convicción OTF — suele anticipar Trend Day o Double Distribution Day.
2. **Open-Test-Drive (OTD):** El precio prueba primero una referencia clave (`pVAH`, `pVAL` o extremo previo), es rechazado por falta de continuidad y acelera con fuerza en dirección opuesta.
3. **Open-Rejection-Reverse (ORR):** El precio avanza en un sentido al abrir, encuentra una cola (`Tail`) definida de compra o venta, cruza de vuelta la apertura y cede el control al lado contrario.
4. **Open-Auction (OA):** Apertura tranquila dentro del valor previo con rotación bilateral y sin urgencia — favorece Normal Day o jornada equilibrada.

---

## Sección 4: Marco profesional de lectura TPO en 5 pasos

Aplique esta disciplina de cinco pasos al analizar una estructura TPO:

1. **Ubicación de apertura y relación con el valor:** Evalúe si la sesión abre dentro, fuera o con hueco respecto al Área de Valor de ayer (`pVAH–pVAL`) o de los últimos 2–7 días.
   * *Apertura dentro:* Priorice equilibrio y rotaciones entre los límites del valor previo.
   * *Apertura fuera:* Sostenerse fuera inicia tendencia; reingresar activa la **Regla del 80 %**.
2. **Seguimiento de Initial Balance (IB), extensiones y RF:** Mida la amplitud de IB tras la primera hora. Una IB estrecha advierte potencial de expansión. Ante una ruptura de IB, compruebe si es un barrido breve o aceptación sostenida respaldada por extensiones `IB±½ / IB±1`, migración del `dPOC` y `RF` direccional.
3. **Mapeo de anomalías estructurales y objetivos:** Señale todos los **Poor High / Poor Low (`PH/PL`)**, **Single Prints (`SP`)**, **Ledges** y **Virgin TPO POC**. El mercado tiende a reparar subastas inconclusas y probar vacíos de Single Prints.
4. **Alineación TPO + Volume Profile:** Contraste la aceptación temporal (`tPOC`) con la concentración de volumen (`vPOC`, `HVN/LVN`). Si `tPOC` y `vPOC` coinciden, el consenso institucional es sólido. Si divergen (mucho tiempo arriba pero volumen concentrado abajo), aumenta el riesgo de retroceso rápido.
5. **Ejecución y confirmación por flujo de órdenes:** Al llegar el precio a un nivel TPO decisivo, verifique la reacción viva en el flujo de órdenes (absorción en Footprint / Delta o ruptura agresiva) antes de ejecutar su plan de riesgo.

---

## Sección 5: Escenarios estructurales TPO (Playbook) y gestión del riesgo

### Escenario 1: Regla del 80 % (Rotación interna del Área de Valor)

* **Condición de mercado:** Apertura fuera del Área de Valor del día anterior (por encima de `pVAH` o por debajo de `pVAL`).
* **Detonante:** El precio reingresa en el Área de Valor previa y permanece dos periodos TPO estándar consecutivos (1 hora completa de aceptación temporal en bloques clásicos de 30 minutos) dentro del valor.
* **Lógica estadística:** En las observaciones de Market Profile, cuando el precio regresa desde fuera del valor y consolida aceptación temporal dentro, aumenta notablemente la probabilidad de rotar hasta el límite opuesto (`pVAH → pVAL` o `pVAL → pVAH`).
* **Confirmación e invalidación (lógica de stop-loss):** Se evalúa tras confirmar la aceptación temporal o en un pequeño retroceso al borde del valor; la invalidación se sitúa más allá del extremo de giro fuera del Área de Valor.

### Escenario 2: Retest de Single Prints y continuidad de tendencia

* **Condición de mercado:** Un día Normal Variation o Double Distribution Trend deja `Single Prints` claros tras un tramo de impulso firme.
* **Detonante:** La toma de beneficios devuelve el precio hacia el borde inicial de los Single Prints.
* **Zona de confirmación:** Cuando el precio toca el borde de los Single Prints sin reentrar en el bloque antiguo de letras, buscar defensa confirmada en el flujo de órdenes.
* **Invalidación (lógica de stop-loss):** Situada detrás del nivel en que los Single Prints se rellenan por completo reingresando al área de valor anterior.
* **Objetivos estructurales:** Máximo/mínimo de la sesión y cualquier extremo inacabado cercano (`Poor High` / `Poor Low`).

### Escenario 3: Extensión fallida de IB y giro confirmado por Tail

* **Condición de mercado:** Entorno equilibrado de Normal Day o Neutral Day.
* **Detonante:** El precio supera `IB High` (o cae bajo `IB Low`) sin sostener tiempo fuera y deja una `Selling/Buying Tail` clara al volver dentro de la IB.
* **Zona de confirmación:** En el primer retroceso tras reacomodarse dentro de la IB, buscar confirmación estructural en sentido contrario.
* **Invalidación (lógica de stop-loss):** Colocada varios ticks más allá de la punta de la cola de rechazo (`Tail`).
* **Objetivos estructurales:** Primera referencia en el `tPOC` de la sesión; segunda referencia en el límite opuesto de la IB.

### Reglas críticas de gestión del riesgo y 5 errores a evitar

* **Nunca coloque stops justo detrás de un Poor High / Poor Low:** Los extremos inacabados actúan como imanes de liquidez y generan barridos frecuentes; espere una cola real de rechazo tras su reparación.
* **No fuerce la Regla del 80 % en días tendenciales fuertes:** Con un `Open-Drive` impulsado por OTF, ir contra tendencia ante breves retrocesos conlleva pérdidas severas.
* **No ignore la divergencia entre `tPOC` y `vPOC`:** `tPOC` señala dónde permaneció más tiempo el precio y `vPOC` dónde giró más capital. Cuando se separan, el mercado suele reaccionar primero al `vPOC`.
* **No defina el tipo de día antes de terminar la primera hora:** Clasificar la jornada antes de completarse el `Initial Balance` lleva a posicionamientos prematuros.
* **Adapte la duración del bloque al mercado:** Los futuros tradicionales (`ES`, `NQ` y `RTH` de EE. UU.) utilizan bloques de 30 minutos, mientras que los mercados cripto 24/7 ofrecen lecturas más consistentes con **bloques de 60 minutos** en la sesión `UTC` de 24 h junto con los **perfiles TPO compuestos de 2 y 7 días**.

---

## TPO (Market Profile) en Quantsion Terminal

En la vista **LEVELS** de [Quantsion Terminal](https://quantsion.com/es/terminal.html), los perfiles TPO de sesión única (`Sesión` UTC por letras y `RTH`) junto con los **perfiles compuestos** de **2 días** (ayer + hoy) y **7 días** (últimos 7 días cerrados + hoy) se siguen en vivo con `tPOC`, `tVAH`, `tVAL`, `Initial Balance (IB)` y extensiones `IB±½ / IB±1`, `Buying/Selling Tail`, `Poor High / Poor Low (PH/PL)`, `Single Prints (SP)`, ruta `dPOC`, `Rotation Factor (RF)`, posición de apertura frente a `pVAH/pVAL` y forma de perfil `P / b / D / Thin`.

> **Aviso legal:** Esta guía tiene fines exclusivamente educativos e informativos y no constituye asesoramiento financiero, recomendación de inversión ni servicio de señales. **Quantsion Software LLC** — Sheridan, WY 82801, United States · [quantsion.com](https://quantsion.com/es/)
