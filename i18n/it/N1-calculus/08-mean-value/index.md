---
title: Il teorema del valor medio
source: content/N1-calculus/08-mean-value/index.md
source_hash: "22b46222"
translator: agent
reviewed_by: ""
---

Un'automobile percorre 150 chilometri in 2 ore, quindi la sua velocità media è di 75 chilometri orari. C'è stato un istante in cui il tachimetro indicava esattamente 75? La risposta è sì. Se la velocità fosse stata sempre inferiore a 75, l'automobile avrebbe percorso meno di 150 chilometri in 2 ore; se fosse stata sempre superiore a 75, ne avrebbe percorsi di più. Il teorema del valor medio rende rigoroso questo ragionamento. Per una funzione derivabile $f$ su $[a, b]$, esiste un punto $c$ compreso tra $a$ e $b$ in cui la retta tangente è parallela alla corda che unisce $(a, f(a))$ a $(b, f(b))$, come nella @fig:mvt-slope.

::: figure fig:mvt-slope {fig=n1-mvt-slope width=0.8}
Il grafico di $\sqrt x$ su $[0, 4]$ e la sua corda da $(0, 0)$ a $(4, 2)$, con pendenza $\tfrac12$. In $c = 1$ la derivata $1/(2\sqrt c)$ vale anch'essa $\tfrac12$, quindi la retta tangente in $(1, 1)$, disegnata a colori, è parallela alla corda.
:::

Nel Capitolo 7 abbiamo calcolato le derivate a partire dalle funzioni. Questo capitolo va nella direzione opposta: dalla derivata ricava informazioni sulla funzione. Lo strumento è una catena di tre risultati. Il teorema di Fermat afferma che la retta tangente è orizzontale in un massimo locale. Il teorema di Rolle lo usa, insieme al teorema di Weierstrass del Capitolo 6, per trovare una tangente orizzontale tra due valori uguali. Il teorema del valor medio inclina la figura di Rolle. Ne segue che una funzione con derivata nulla su un intervallo è costante, e che una funzione con derivata positiva cresce. Il capitolo dimostra poi il teorema di Darboux, che afferma che una derivata non può avere salti, e la regola di L'Hôpital per i limiti di quozienti. Si conclude con le funzioni convesse, la disuguaglianza di Jensen e lo studio del grafico a partire dai segni di $f'$ e $f''$.

## Obiettivi

Dopo questo capitolo saprai:

- determinare il valore massimo e il valore minimo di una funzione derivabile su un intervallo chiuso;
- enunciare e dimostrare il teorema di Rolle e il teorema del valor medio, e usarli per contare le radici e per dimostrare disuguaglianze;
- stabilire dal segno di $f'$ dove una funzione cresce, e calcolare limiti di quozienti con la regola di L'Hôpital;
- stabilire dal segno di $f''$ dove una funzione è convessa, applicare la disuguaglianza di Jensen e tracciare il grafico di una funzione a partire dalle sue derivate.

## Prerequisiti

Ti servono la derivata e le sue regole dal Capitolo 7: la @def:derivative, la @def:differentiable-on, il @thm:derivative-rules, il @thm:chain-rule e la @def:higher-derivative. Dal Capitolo 6 ti servono il teorema di Weierstrass (@thm:extreme-value), con massimi e minimi come nella @def:int-extremum, e il teorema dei valori intermedi (@thm:intermediate-value). Dal Capitolo 5 ti servono i limiti laterali (@def:one-sided-limit) e i limiti all'infinito (@def:limit-at-infinity). Il fatto che i limiti conservano le disuguaglianze deboli è la @prop:limit-preserves-le del Capitolo 2; con il criterio sequenziale (@thm:sequential-criterion) vale anche per i limiti di funzioni.
