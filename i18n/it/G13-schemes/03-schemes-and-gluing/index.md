---
title: Schemi e incollamento
source: content/G13-schemes/03-schemes-and-gluing/index.md
source_hash: "417b8c3c"
translator: agent
reviewed_by: ""
---

Prendi la frazione $3/5$ e riducila modulo primi piccoli. Modulo $2$ è $1$, modulo $3$ è $0$ e modulo $7$ è $2$, poiché lì $5 \cdot 2 = 10 = 3$. Modulo $5$ il denominatore è $0$ e non c'è risposta in $\mathbb{F}_5$. G7 ha un nome per questa risposta su un campo: è il punto all'infinito della retta proiettiva. Quindi la frazione $3/5$ è un cammino che passa per un punto sopra ogni numero primo, e in $5$ passa per $\infty$ (@fig:schm-opening).

::: figure fig:schm-opening {fig=g13-schm-opening width=0.95}
Le rette proiettive su $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ e $\mathbb{F}_7$, ciascuna con i suoi punti $0, 1, \dots, p - 1$ e $\infty$. Il cammino di un numero razionale passa per i suoi resti. I cammini di $0$ e $2$ si incontrano sopra $2$, e il cammino di $3/5$ incontra il cammino di $\infty$ sopra $5$.
:::

Il cammino vive in uno spazio, la retta proiettiva su $\mathbb{Z}$. Che cos'è questo spazio, quando non c'è un campo e non ci sono rette per l'origine?

In questo capitolo lo incolliamo da due copie dello schema affine $\operatorname{Spec}\mathbb{Z}[t]$. Uno spazio che è incollato da schemi affini è uno schema. La maggior parte degli schemi ha troppo poche funzioni globali per essere affine, quindi impariamo a lavorare con i pezzi e a dimostrare che una risposta non dipende dalla scelta dei pezzi. Alla fine, le varietà di G7 sono una parte di questo mondo.

## Obiettivi

Dopo questo capitolo potrai:

- incollare schemi da pezzi e verificare la condizione sulle intersezioni triple;
- costruire $\mathbb{P}^n$ su un anello qualsiasi e determinarne i punti a valori in un anello locale;
- dimostrare una proprietà per tutti gli aperti affini quando la conosci per un ricoprimento;
- distinguere schemi ridotti, irriducibili e integri e calcolare un campo delle funzioni;
- decidere con le funzioni globali se uno schema è affine;
- passare da una varietà di G7 al suo schema e viceversa.

## Prerequisiti

Ti servono i Capitoli 1 e 2 di questo libro: incollamento di spazi localmente anellati, l'aperto $X_f$, il fascio strutturale di $\operatorname{Spec} A$ e le applicazioni verso uno schema affine. Da A7 ti servono [[noetherian-ring|anelli noetheriani]], [[reduced-ring|anelli ridotti]] e i [[generic-point|punti generici]] di uno spettro. Da G7 ti servono lo spazio proiettivo e le [[prevariety|prevarietà]] della Sezione 12.4. La @sec:g13-recall elenca questi fatti con le loro etichette.
