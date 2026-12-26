---
title: Riepilogo
source: content/N7-functional-analysis/07-weak-topologies/summary.md
source_hash: "c76305b8"
translator: agent
reviewed_by: ""
---

- Una successione limitata in uno spazio di dimensione infinita può non avere sottosuccessioni convergenti in norma. Una successione ortonormale tende a $0$ se accoppiata con ogni vettore fissato (@prop:wtop-orthonormal), e le somme di vettori unitari in $c_0$ hanno accoppiamenti che convergono a un punto del biduale (@sec:wtop-examples).
- La topologia debole di uno spazio normato è la topologia iniziale del suo duale (@def:wtop-weak). Le successioni debolmente convergenti sono limitate (@prop:wtop-bounded). In dimensione finita la topologia debole e quella della norma coincidono (@prop:wtop-finite-dim), e in dimensione infinita la sfera unitaria è debolmente densa nella palla unitaria (@prop:wtop-sphere-dense).
- Un insieme convesso è debolmente chiuso esattamente quando è chiuso in norma, e un limite debole è un limite in norma di combinazioni convesse (@thm:wtop-mazur). Le funzioni convesse continue sono debolmente semicontinue inferiori, e nel limite debole la norma può diminuire (@cor:wtop-lower-semicontinuous).
- La topologia debole\* di $X^*$ è la topologia della convergenza puntuale su $X$ (@def:wtop-weak-star). Su $C(K)^*$ è la convergenza degli integrali di funzioni continue, e l'applicazione $t \mapsto \delta_t$ è un omeomorfismo sulla sua immagine (@prop:wtop-dirac). Gli insiemi polari sono debolmente\* chiusi e convessi (@def:wtop-polar).
- La palla unitaria chiusa di un duale è compatta nella topologia debole\*, poiché è un sottoinsieme chiuso di un prodotto di intervalli compatti (@thm:wtop-alaoglu). Per uno spazio separabile la palla è metrizzabile, e le successioni limitate hanno sottosuccessioni debolmente\* convergenti (@prop:wtop-sequential). Ogni applicazione continua di uno spazio metrico compatto ha una misura di probabilità invariante (@prop:wtop-invariant-measure), e l'@alg:wtop-empirical calcola le misure empiriche di una rotazione.
- La palla di $X$ è debolmente\* densa nella palla di $X^{**}$ (@thm:wtop-goldstine). Uno spazio di Banach è riflessivo esattamente quando la sua palla unitaria chiusa è debolmente compatta, e allora ogni successione limitata ha una sottosuccessione debolmente convergente (@thm:wtop-reflexive-ball). Una funzione convessa continua che cresce all'infinito ha un minimo su un insieme chiuso e convesso di uno spazio riflessivo (@prop:wtop-direct-method).
- Un insieme convesso compatto nella topologia debole o debole\* è l'inviluppo convesso chiuso dei suoi punti estremi (@thm:wtop-krein-milman). I punti estremi della palla duale di $C(K)$ sono $\pm \delta_t$ (@prop:wtop-extreme-ck). Le palle di $c_0$ e di $L^1[0, 1]$ non hanno punti estremi, quindi questi spazi non sono isometrici a duali (@prop:wtop-c0-not-dual). Un punto estremo delle misure che si annullano su un'algebra dà il teorema di Stone-Weierstrass (@thm:wtop-de-branges).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{B}_X$ | la palla unitaria chiusa di uno spazio normato $X$ | @sec:weak-topologies |
| $x_n \rightharpoonup x$ | $x_n$ tende debolmente a $x$ | @sec:wtop-weak |
| $\overline{\operatorname{conv}} A$ | l'inviluppo convesso chiuso di $A$ | @sec:wtop-mazur |
| $\delta_t$ | la misura di Dirac in $t$, il funzionale $u \mapsto u(t)$ su $C(K)$ | @sec:wtop-weak-star |
| $^\circ$ | l'insieme polare $A^\circ$ di un insieme $A$, in $X^*$ | @sec:wtop-weak-star |
| $\operatorname{ext} A$ | l'insieme dei punti estremi di un insieme convesso $A$ | @sec:wtop-krein-milman |
