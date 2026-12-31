---
title: Riepilogo
source: content/G4-manifolds/03-submersions-immersions/summary.md
source_hash: "92b6efe6"
translator: agent
reviewed_by: ""
---

- Il rango di un'applicazione liscia $F$ in $p$ è il rango di $dF_p$ (@def:sie-rank). Un'immersione ha un differenziale iniettivo in ogni punto, e una submersione un differenziale suriettivo (@def:sie-immersion, @def:sie-submersion). Il rango può solo aumentare nelle vicinanze di un punto (@prop:sie-rank-semicontinuous). L'altezza sul toro in piedi perde rango in quattro punti, e la figura a otto $(\sin 2t, \sin t)$ è un'immersione iniettiva.
- Teorema del rango: un'applicazione di rango costante $r$ assume la forma $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$ in carte opportune (@thm:sie-rank-theorem). La dimostrazione usa due volte il teorema della funzione inversa. Le immersioni sono localmente inclusioni e le submersioni sono localmente proiezioni (@cor:sie-local-forms).
- Un embedding liscio è un'immersione che è un omeomorfismo sulla sua immagine (@def:sie-smooth-embedding). La figura a otto su un intervallo aperto e la retta densa di pendenza irrazionale sul toro sono immersioni iniettive che non sono embedding (@prop:sie-figure-eight, @prop:sie-dense-line). Un'immersione iniettiva propria, per esempio quella di una varietà compatta, è un embedding (@thm:sie-proper-embedding).
- Una sottovarietà regolare è un sottoinsieme con la topologia indotta e una struttura liscia che rende l'inclusione un embedding (@def:sie-embedded-submanifold). Un sottoinsieme è una sottovarietà regolare esattamente quando ammette carte adattate, e in tal caso la sua struttura è unica (@thm:sie-slice-chart). I grafici di applicazioni lisce e le immagini di embedding sono esempi (@prop:sie-graph). Lo spazio tangente $T_pS$ è un sottospazio di $T_pM$, formato dalle velocità delle curve in $S$ (@prop:sie-tangent-subspace).
- Un punto critico di $F$ è un punto in cui $dF_p$ non è suriettiva, e un valore regolare è un valore il cui insieme di livello non contiene punti critici (@def:sie-critical-point, @def:sie-regular-value). Un insieme di livello regolare $F^{-1}(c)$ è una sottovarietà regolare chiusa di dimensione $m - n$, con $T_pS = \ker dF_p$ (@thm:sie-regular-level-set). Il cono $x^2 + y^2 = z^2$ al valore critico $0$ non è una varietà.
- Le sfere, $O(n)$ di dimensione $n(n-1)/2$ con $T_I O(n)$ dato dalle matrici antisimmetriche, $SO(n)$, $SL(n, \mathbb{R})$ di dimensione $n^2 - 1$ e $O(2, 1)$ di dimensione $3$ sono insiemi di livello regolare (@prop:sie-orthogonal-group, @prop:sie-lorentz). Le carte di Cayley di $SO(3)$ danno la stessa struttura (@prop:sie-so3).
- Un'applicazione liscia è una submersione esattamente quando ammette sezioni locali per ogni punto (@thm:sie-submersion-sections). Le submersioni sono applicazioni aperte (@prop:sie-open-map), e un'applicazione definita sull'immagine di una submersione suriettiva è liscia quando la sua composizione con la submersione lo è (@cor:sie-characteristic).
- L'applicazione di Hopf $H(z_1, z_2) = (2 z_1 \bar{z}_2, |z_1|^2 - |z_2|^2)$ è una submersione di $S^3$ su $S^2$ le cui fibre sono le circonferenze $\lambda z$ (@prop:sie-hopf-map). Nella rappresentazione stereografica due fibre qualsiasi sono circonferenze allacciate.
- Una sottovarietà immersa è un sottoinsieme con una topologia e una struttura liscia che rendono l'inclusione un'immersione (@def:sie-immersed-submanifold). La figura a otto ne ammette due. Un'applicazione liscia in $M$ a valori in $S$ è liscia in $S$ quando è continua in $S$, e sempre quando $S$ è regolare (@thm:sie-immersed-smooth).
- Le superfici regolari di G3 sono le sottovarietà regolari di dimensione $2$ di $\mathbb{R}^3$, e i teoremi del grafico e dell'insieme di livello di G3 sono casi particolari di questo capitolo (@sec:sie-link-g3).
- Al calcolatore, il rango di una matrice jacobiana è il numero dei suoi valori singolari superiori a una tolleranza (@alg:sie-rank). Il differenziale dell'applicazione di Hopf ha valori singolari $2$, $2$ e $0$ in ogni punto (@alg:sie-hopf).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{rank}_{p} F$ | il rango di un'applicazione liscia $F$ in un punto $p$, il rango del suo differenziale $dF_p$ | @sec:sie-rank |
