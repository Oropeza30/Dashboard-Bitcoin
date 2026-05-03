# Dashboard BTC

Indicador para TradingView escrito en Pine Script v5. Consolida en una sola pantalla una serie de indicadores de ciclo, tendencia y momentum pensados específicamente para el análisis de Bitcoin en timeframe semanal. El objetivo es tener una lectura rápida del estado del mercado sin necesidad de abrir múltiples ventanas o herramientas externas.

El dashboard se divide en dos paneles: uno a la derecha con los indicadores principales organizados por categoría, y otro opcional a la izquierda con la leyenda de símbolos visuales del gráfico.


## Requisitos

Para que todos los indicadores funcionen correctamente se necesita acceso a datos de Glassnode y CoinMetrics desde TradingView. Esto requiere un plan de TradingView que incluya estas fuentes. Si no se tiene acceso, los indicadores on-chain (MVRV-Z y NUPL) mostrarán valores nulos, pero el resto del dashboard funciona con normalidad.


## Configuración

Desde la ventana de configuración del indicador se pueden ajustar los siguientes parámetros:

- Timeframe del dashboard: por defecto semanal. Afecta los cálculos de Hull, WMA 200 y Chandelier.
- Length Base HMA: período base de las Hull Moving Averages. Por defecto 55.
- Multiplicadores H1, H2, H3: escalan el período base para generar tres Hulls de distinta velocidad.
- OROP Length, Overbought, Oversold: parámetros del RSI Hull.
- MVRV-Z Period, Z-Score Top, Z-Score Bottom: parámetros del motor on-chain.
- Visibilidad de secciones: cada bloque de la tabla (Hulls W, Hulls 3D, Hulls 1D, ALMAs) se puede mostrar u ocultar individualmente.
- Leyenda de símbolos: por defecto oculta. Se activa desde la configuración cuando se necesita referencia visual.


## Indicadores de Ciclo Macro

Esta sección agrupa los indicadores orientados a identificar techos y suelos de ciclo. Son de actualización lenta y se interpretan en el contexto del ciclo completo de Bitcoin, no vela a vela.

### MVRV-Z Score

Mide la diferencia entre el Market Cap y el Realized Cap de Bitcoin, normalizada por la desviación estándar histórica del Market Cap. Cuando el valor es positivo y alto, el mercado en su conjunto tiene ganancias no realizadas importantes, lo que históricamente ha coincidido con zonas de distribución. Cuando el valor es negativo, el mercado está en pérdida no realizada neta, lo que ha coincidido con suelos históricos.

Los datos provienen de Glassnode (Market Cap) y CoinMetrics (Realized Cap).

Estados y rangos de referencia:

- Capitulacion: por debajo de -0.5
- Infravalorado: entre -0.5 y 0
- Recuperacion: entre 0 y 1.0
- Expansion: entre 1.0 y 2.5
- Caliente: entre 2.5 y 4.0
- Euforia: entre 4.0 y 6.0
- Techo Extremo: por encima de 6.0

El valor se muestra con una flecha direccional que indica si el indicador subio, bajo o se mantuvo respecto a la vela anterior.

### NUPL (Net Unrealized Profit/Loss)

Derivado de los mismos datos que el MVRV-Z, el NUPL expresa como porcentaje del Market Cap total cuanta ganancia o perdida no realizada existe en el sistema. Se interpreta como un proxy del estado emocional agregado del mercado.

La formula es: (Market Cap - Realized Cap) / Market Cap.

Estados y rangos:

- Capitulacion: por debajo de -25%
- Zona de riesgo: entre -25% y 0%
- Transicion: entre 0% y 25%
- Expansion saludable: entre 25% y 50%
- Zona de distribucion: entre 50% y 75%
- Techo de ciclo: por encima de 75%

El valor se muestra en porcentaje con flecha direccional.

### RSI Hull

Oscilador que aplica la logica del RSI pero construido sobre Hull Moving Averages en lugar de cambios de precio simples. Usa un periodo de 365 dias calculado en timeframe diario. Al basarse en HMAs en lugar de SMA, reacciona mas rapido a los cambios de tendencia y filtra mejor el ruido.

Los calculos se hacen en base diaria independientemente del timeframe del grafico, lo que lo hace consistente en cualquier vista.

Estados:

- Suelo: por debajo de 20
- Sobreventa: entre 20 y 35
- Neutral bajo: entre 35 y 45
- Neutral alto: entre 45 y 60
- Sobrecompra: entre 60 y 75
- Techo: por encima de 75

### Pi Cycle

Indicador compuesto por cuatro medias moviles que detecta techos y suelos de ciclo mediante cruces especificos. Fue descubierto empiricamente por Philip Swift y ha marcado con precision los tres ultimos techos de ciclo de Bitcoin.

Las cuatro medias son:

Para el techo: SMA 113 (t1) y SMA 355 multiplicada por 2 (t2). Cuando t1 cruza hacia arriba a t2 se confirma el techo.

Para el suelo: EMA 150 (b2) y SMA 471 multiplicada por 0.745 (b1). Cuando b2 cruza hacia abajo a b1 se confirma el suelo.

Todos los calculos se hacen en timeframe diario para mantener la precision original del indicador independientemente del timeframe del grafico.

El dashboard muestra el estado del cruce, los precios actuales de las lineas de techo (t2) y piso (b1) con sus flechas de direccion, y cuando el mercado se acerca a menos del 10% de distancia entre las medias, muestra el porcentaje exacto de distancia como alerta temprana.

Estados:

- Ciclo medio: sin senales proximas
- Acercandose techo / suelo: distancia entre medias menor al 10%
- Cruce inminente: distancia menor al 2%
- Top / Suelo confirmado: cruce producido

### WMA 200 (Ciclo)

Mide la distancia porcentual del precio respecto a la WMA de 200 periodos en el timeframe configurado. Es una referencia clasica de tendencia macro. Valores muy negativos indican que el precio esta muy por debajo de su media historica de largo plazo, lo que históricamente ha coincidido con zonas de panico y oportunidad. Valores muy positivos indican sobreextension.

Estados:

- Panico compra: por debajo de -30%
- Compra debil: entre -30% y -10%
- Atencion: entre -10% y 0%
- Neutral: entre 0% y 50%
- Alto: entre 50% y 100%
- Muy alto: entre 100% y 200%
- Bullrun: por encima de 200%


## Indicadores de Tendencia

Esta seccion agrega senales de momentum y estructura para determinar el sesgo direccional en el corto y mediano plazo.

### Confluencia de Tendencia

Puntaje compuesto que agrega cuatro componentes en un valor numerico unico. El objetivo es tener una lectura sintetica del estado de la tendencia considerando multiples dimensiones a la vez.

Los componentes son:

WMA 200: aporta hasta +/- 2.0 puntos segun si el precio esta sobre o bajo la media, con un bonus proporcional a la distancia.

Chandelier Exit: aporta +/- 1.5 puntos segun la direccion de la tendencia.

Alineacion de Hulls: aporta +/- 2.0 puntos si las tres Hulls estan perfectamente alineadas en la misma direccion (H1 > H2 > H3 o viceversa).

Aceleracion: aporta hasta +/- 1.5 puntos segun si las tres Hulls estan acelerando en la misma direccion (derivada segunda positiva o negativa en las tres).

Factor de ciclo simetrico: cuando los indicadores de ciclo macro detectan un extremo (techo o suelo), el puntaje en esa direccion se modera multiplicandolo por 0.5. Esto evita senales de tendencia excesivamente optimistas o pesimistas cuando el mercado esta en un extremo historico.

El rango practico del puntaje es aproximadamente entre -5 y +5.

Estados:

- Capitulacion: por debajo de -3.5
- Bajista: entre -3.5 y -2.0
- Sesgo negativo: entre -2.0 y -0.5
- Neutral: entre -0.5 y 0.5
- Sesgo positivo: entre 0.5 y 2.0
- Alcista: entre 2.0 y 3.5
- Euforia: por encima de 3.5

### Chandelier Exit

Sistema de trailing stop basado en ATR que define la tendencia segun si el precio supera o cae por debajo del stop calculado. Usa un periodo de 22 velas y un multiplicador de 4.0 sobre el ATR.

En modo Long, el stop sube pero nunca baja. En modo Short, el stop baja pero nunca sube. Un cambio de direccion ocurre cuando el precio rompe el stop vigente en la vela anterior.

El parametro 4.0 de multiplicador es conservador: genera pocas senales falsas pero puede mantenerse en una direccion durante correcciones importantes.

Muestra el estado actual (LONG o SHORT) y la fecha del ultimo cambio de direccion.

### Cruce de Hulls

Analiza la posicion relativa de las tres Hull Moving Averages para determinar la estructura de tendencia.

Estados:

- Alcista fuerte: H1 > H2 > H3 (alineacion perfecta alcista)
- Bajista fuerte: H1 < H2 < H3 (alineacion perfecta bajista)
- Recuperacion: H1 > H2 pero H2 < H3 (recuperacion dentro de tendencia bajista mayor)
- Debilidad: H1 < H2 pero H2 > H3 (perdida de momentum dentro de tendencia alcista)

### Cruce HMA (Momentum)

Complementa el cruce de Hulls con informacion de la derivada de H1 respecto a H2. Distingue entre cuatro intensidades de momentum: LONG++, LONG+, SHORT-- y SHORT-, segun si la aceleracion acompaña o contradice la tendencia actual.


## Indicadores ALMA

Esta seccion usa Arnaud Legoux Moving Averages (ALMA) de tres periodos distintos: 21, 50 y 150 velas. El ALMA reduce el lag respecto a una SMA convencional y tiene menos ruido que una EMA.

### Deteccion de Suelo

Detecta cuando la ALMA 50 cae bajo la WMA 200 local, lo que historicamente ha marcado zonas de capitulacion en Bitcoin. Muestra tres niveles de alerta: piso inminente (cruce recien ocurrido), zona de piso (estado activo) y giro confirmado (cuando la pendiente de la ALMA 50 vuelve a ser positiva despues del cruce).

### Cruce ALMA (Estructura Macro)

Analiza la posicion relativa entre ALMA 21, 50 y 150 para determinar la estructura de largo plazo.

Estados:

- Bullish ++: ALMA 50 sobre ALMA 150 y ALMA 21 sobre ALMA 50 (estructura completamente alcista)
- Bullish +: ALMA 50 sobre ALMA 150 pero ALMA 21 por debajo (estructura alcista con momentum debilitandose)
- Bearish -: ALMA 50 bajo ALMA 150 pero ALMA 21 por encima (estructura bajista con rebote)
- Bearish --: todo alineado a la baja

### ALMA Precio

Analiza la posicion del precio de cierre respecto a las tres ALMAs para determinar si el precio esta en zona segura o de riesgo.

### Alerta Cascada

Detecta cruces bajistas de ALMA 21 o ALMA 50 por debajo de ALMA 150. Estos cruces suelen preceder movimientos bajistas importantes. Cuando la cascada ocurre mientras el precio sigue sobre la WMA 200 local, el dashboard lo marca como objetivo de soporte a vigilar.

En el grafico aparece como un triangulo azul sobre la vela en el momento del cruce.

### Power Law Capriole

Modelo logaritmico desarrollado por Capriole Investments que proyecta el valor justo de Bitcoin en funcion del tiempo transcurrido desde el bloque genesis. El modelo define cuatro niveles de precio: resistencia, centro, soporte robusto y soporte extremo.

El dashboard muestra en que zona del modelo se encuentra el precio actualmente y la distancia porcentual a la linea central.

Estados:

- Alerta: precio por encima de la linea central
- Neutral: entre la linea central y el soporte robusto
- Compra: entre el soporte robusto y el soporte extremo
- Panico: por debajo del soporte extremo

En el grafico, el fondo cian indica que el precio esta en zona de panico segun este modelo. Un triangulo naranja sobre la vela indica que el precio cruzo la linea central hacia arriba (dentro de un margen del 30% sobre esa linea).


## Señales Visuales en el Grafico

El dashboard dibuja señales directamente sobre el grafico de precio que complementan la informacion de la tabla.

Los fondos de color indican zonas activas de ciclo macro. El rojo senala techo extremo (uno o mas indicadores en limite superior). El violeta senala pre-techo o zona de precaucion. El verde senala suelo extremo. El amarillo senala pre-suelo o zona de acumulacion temprana. El cian senala panico segun el modelo Power Law Capriole.

Los circulos en la parte inferior del grafico marcan la vela exacta donde comenzo una zona extrema de ciclo (rojo para techo, verde para suelo).

Los cuadrados en la parte inferior marcan el inicio y fin de las zonas de panico y compra del modelo Power Law (cian para inicio de panico, verde para salida del panico y entrada en zona de compra).

Los triangulos sobre las velas indican eventos puntuales: azul para cascada bajista de ALMAs y naranja para cruce alcista de la linea central del Power Law.


## Leyenda

La leyenda de simbolos esta desactivada por defecto para no ocupar espacio. Se activa desde la configuracion del indicador en la seccion "Interfaz de Tabla". Muestra los tres sistemas de señales visuales organizados por categoria: Ciclo Macro, Power Law y ALMA.


## Notas

Este indicador esta disenado para Bitcoin en timeframe semanal. Su uso en otros activos o temporalidades no ha sido validado y puede producir lecturas incorrectas, especialmente en los indicadores on-chain que dependen de datos especificos de la red de Bitcoin.

Los indicadores de ciclo macro son de naturaleza lenta y no deben usarse para tomar decisiones de entrada y salida de corto plazo. Su proposito es dar contexto sobre el estado general del ciclo.

Ninguna parte de este indicador constituye asesoramiento financiero.
