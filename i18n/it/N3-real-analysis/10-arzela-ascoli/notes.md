---
title: Note
source: content/N3-real-analysis/10-arzela-ascoli/notes.md
source_hash: "92257099"
translator: agent
reviewed_by: ""
---

## Storia

Giulio Ascoli studiò i limiti di famiglie di curve in una memoria dell'Accademia dei Lincei del 1883-84. Definì la «uguale continuità» di una famiglia, la nostra equicontinuità uniforme, e dimostrò che una famiglia limitata con questa proprietà contiene una successione convergente uniformemente [@ascoli1884]. Questo è il passaggio da 2 a 1 nel @thm:asc-arzela-ascoli. Cesare Arzelà lesse una memoria all'Accademia delle Scienze dell'Istituto di Bologna il 16 dicembre 1894, pubblicata nel 1895. Dimostrò che la condizione è anche necessaria, e trovò così il teorema nella sua forma completa per funzioni su un intervallo [@arzela1895].

Il teorema di esistenza per $y' = f(t, y)$ con $f$ continua è dovuto a Giuseppe Peano. Nel 1890 lo dimostrò per sistemi di equazioni, e osservò che la soluzione non è sempre unica [@peano1890]. Arzelà lesse una seconda memoria a Bologna il 24 marzo 1895, in cui diede la dimostrazione del @thm:asc-peano: le approssimazioni formano una famiglia equicontinua, e una sottosuccessione uniformemente convergente fornisce una soluzione [@arzela1895b]. L'@exr:asc-tonelli segue una variante successiva solitamente attribuita a Leonida Tonelli, le cui approssimazioni guardano indietro di un passo.

Maurice Fréchet inserì questi risultati nella sua tesi del 1906, che definì gli spazi metrici e gli insiemi compatti in generale. Lì descrisse, dopo Ascoli e Arzelà, gli insiemi compatti delle funzioni continue con la distanza di convergenza uniforme [@frechet1906]. Ivar Fredholm risolse le equazioni integrali del secondo tipo con nucleo continuo nel 1903 [@fredholm1903]. Frigyes Riesz isolò poi la proprietà dell'operatore integrale di cui le sue dimostrazioni avevano bisogno. In una memoria del 1918 studiò le equazioni $x - Kx = y$ per un'applicazione lineare compatta $K$ delle funzioni continue con la norma del sup. Dimostrò inoltre che la palla unitaria chiusa di uno spazio di dimensione infinita non è compatta [@riesz1918]. Jean Dieudonné mostrò nel 1950 che il teorema di Peano non vale in $c_0$, con un'equazione del tipo di quella nel riquadro «Attenzione» della @sec:asc-peano [@dieudonne1950].

## Dove porta

Il Capitolo 14 dimostra il teorema di Stone-Weierstrass. Con il teorema di Arzelà-Ascoli, descrive gli insiemi densi e gli insiemi compatti di $C(K)$. N4 dimostra l'esistenza e l'unicità delle soluzioni delle equazioni differenziali, con il teorema di Picard-Lindelöf del Capitolo 8 e il teorema di Peano di questo capitolo. N6 descrive gli insiemi compatti degli spazi $L^p$ mediante una condizione dello stesso tipo, con un controllo uniforme delle traslazioni al posto dell'equicontinuità. N7 sviluppa gli operatori compatti sugli spazi di Banach e di Hilbert, l'alternativa di Fredholm e il teorema spettrale per gli operatori autoaggiunti compatti. Il calcolo delle variazioni, N17, parte dal metodo diretto della @sec:asc-uses.

## Altri libri

[@rudin1976, Capitolo 7] definisce le famiglie equicontinue e dimostra che una successione equicontinua puntualmente limitata su uno spazio metrico compatto ammette una sottosuccessione uniformemente convergente. [@pugh2015, Capitolo 4] dimostra il teorema in un capitolo sugli spazi di funzioni, accanto ai teoremi di Weierstrass e di Picard. [@teschl2012, Capitolo 2] dimostra il teorema di Peano in $\mathbb{R}^n$ con i poligoni di Eulero e il teorema di Arzelà-Ascoli. [@dieudonne1960] dimostra il teorema per applicazioni da uno spazio metrico compatto in uno spazio di Banach, e l'@exr:asc-compact-range tratta il caso delle applicazioni in uno spazio compatto nello stesso modo. In Mathlib, l'equicontinuità in un punto, l'equicontinuità e l'equicontinuità uniforme sono `EquicontinuousAt`, `Equicontinuous` e `UniformEquicontinuous`. Il @thm:asc-uniform-equicontinuity è `CompactSpace.uniformEquicontinuous_of_equicontinuous` e la @prop:asc-lipschitz-family è `LipschitzWith.uniformEquicontinuous`. Il teorema di Arzelà-Ascoli è `ArzelaAscoli.isCompact_of_equicontinuous` e `BoundedContinuousFunction.arzela_ascoli`. Gli operatori compatti sono `IsCompactOperator`. Mathlib non contiene una forma del teorema di Peano [@mathlib2026].
