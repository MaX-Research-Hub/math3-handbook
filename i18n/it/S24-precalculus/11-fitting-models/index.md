---
title: "Quale funzione si adatta? Modelli dai dati e dalle leggi"
source: content/S24-precalculus/11-fitting-models/index.md
source_hash: "584edb66"
translator: agent
reviewed_by: ""
---

Nel 1600 gli astronomi conoscevano sei pianeti. Per ciascuno conoscevano la distanza media $a$ dal Sole, misurata con la distanza della Terra come unità, e il tempo $T$ di un'orbita in anni. Mercurio ha $a = 0.387$ e $T = 0.241$, Marte ha $a = 1.524$ e $T = 1.881$, Giove ha $a = 5.203$ e $T = 11.862$, e Saturno ha $a = 9.537$ e $T = 29.457$. Saturno è 9.5 volte più lontano della Terra, ma il suo anno è 29.5 volte più lungo. C'è una regola che lega $T$ ad $a$? Keplero la cercò per molti anni.

::: figure fig:fit-opening {fig=s24-fit-opening width=0.85}
I sei pianeti noti nel 1600, con la distanza $a$ dal Sole in unità della distanza della Terra in orizzontale e il periodo $T$ in anni in verticale. I punti stanno su una curva che si piega verso l'alto. Quale funzione è?
:::

La @fig:fit-opening mostra i sei punti. Stanno su una curva liscia, ma anche una parabola, un'esponenziale e molte altre funzioni si piegano verso l'alto. Questo capitolo riguarda la scelta di una funzione adatta a dei dati o a una situazione. Impariamo a leggere la famiglia di un modello da una tabella: dalle sue differenze, dai suoi rapporti e da due grafici con scale logaritmiche che trasformano la famiglia giusta in una retta. Poi costruiamo modelli dalle leggi anziché dai dati e misuriamo quanto bene un modello si adatta. Nella @sec:fit-power-laws i pianeti rivelano la loro regola.

::: note {for=teachers}
Le sezioni dalla @sec:fit-differences alla @sec:fit-power-laws leggono la famiglia di un modello da una tabella: le differenze per rette e parabole, i rapporti e il grafico semilogaritmico per le esponenziali, e il grafico bilogaritmico per i modelli di potenza. La @sec:fit-laws costruisce modelli dalle leggi e ne controlla le unità, e la @sec:fit-residuals giudica un modello con i residui e presenta l'idea dei minimi quadrati. Gli studenti spesso prendono le differenze di una tabella i cui passi non sono uguali, oppure il logaritmo di una temperatura invece del suo eccesso rispetto all'ambiente. Si fidano anche di un modello ben oltre i propri dati. Un foglio di calcolo fa risparmiare tempo, ma gli studenti dovrebbero calcolare a mano una tabella di ciascun tipo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. decidere dalle differenze di una tabella con passi uguali se si adatta un modello lineare o quadratico, e trovare il modello;
2. decidere dai rapporti se si adatta un modello esponenziale, disegnare un grafico semilogaritmico e leggervi il fattore di crescita, il valore iniziale e il tempo di raddoppio o di dimezzamento;
3. disegnare un grafico bilogaritmico, riconoscervi un modello di potenza, che appare come una retta, e leggere l'esponente dalla pendenza;
4. costruire un modello da una descrizione o da una legge, controllarne le unità e scegliere tra modelli lineari, quadratici, esponenziali, di potenza, periodici e logistici;
5. calcolare residui, tracciare a mano una retta per il punto delle medie, leggere un grafico dei residui, spiegare il pericolo dell'estrapolazione e dire che cosa significano i minimi quadrati.

## Che cosa ti serve

Da S9 servono la [[proportional-relationship|proporzionalità diretta]] e la [[inverse-proportion|proporzionalità inversa]]. Da S14 servono la [[slope-of-line|pendenza di una retta]], i [[scatter-plot|grafici di dispersione]], le [[trend-line|rette di tendenza]] con la retta dei due gruppi (@prop:trd-groups) e il [[linear-model|modello lineare]]. Da S15 serve la [[quadratic-function|funzione di secondo grado]]. Da S18 servono il [[exponential-model|modello esponenziale]], il [[logarithm|logaritmo]] con le sue proprietà (@thm:logl-product e @thm:logl-power), il [[doubling-time|tempo di raddoppio]], il [[half-life|tempo di dimezzamento]], il [[semi-log-graph|grafico semilogaritmico]] e la [[logarithmic-scale|scala logaritmica]]. Da S19 serve la [[sinusoid|sinusoide]] con la sua [[amplitude|ampiezza]] e il periodo. Da S20 servono le [[difference-sequence|differenze]], le [[second-differences|seconde differenze]] con il @thm:npt-second e le [[geometric-sequence|successioni geometriche]]. Da questo libro servono le dodici funzioni della @sec:twelve-functions, la funzione logistica (@def:twf-logistic) e le orbite di Keplero della @sec:fdx-orbits.
