---
title: Due punti senza cammino minimo
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/01-hori-opening.md
source_hash: "297af4dd"
translator: agent
reviewed_by: ""
---

Sia $M = \mathbb{R}^2 \setminus \{0\}$ munito della metrica del piano, e siano $p = (-1, 0)$ e $q = (1, 0)$. Per $h > 0$ i due segmenti da $p$ a $(0, h)$ e da lì a $q$ hanno lunghezza totale $2\sqrt{1 + h^2}$. Quindi $d(p, q) \le 2$. Una curva in $\mathbb{R}^2$ da $p$ a $q$ ha lunghezza almeno $2$, con uguaglianza solo se percorre il segmento. Il segmento contiene $0$. Quindi $d(p, q) = 2$ e nessuna curva in $M$ ha questa lunghezza.

Il difetto si vede in tre modi.

1. *Geodetiche.* La geodetica $\gamma(t) = (-1 + t, 0)$ va da $p$ verso $q$. Si ferma all'istante $1$.
2. *Distanza.* I punti $(-\frac1k, 0)$ formano una successione di Cauchy rispetto a $d$. Non ha limite in $M$.
3. *Insiemi compatti.* L'insieme $\{x \in M : |x| \le 1\}$ è chiuso in $M$ e limitato. Non è compatto.

In ogni caso il punto mancante è la causa del problema. Ma in generale una varietà non ha uno spazio più grande attorno a sé, quindi servono condizioni su $M$ stessa. La Sezione 6.3 mostra che le tre condizioni sono equivalenti.

Le condizioni sono sufficienti per l'esistenza di cammini minimi, ma non sono necessarie. In un disco aperto del piano, il segmento è una curva minima tra due punti qualsiasi. Ma il disco ha gli stessi tre difetti.

::: check chk:hori-opening
1. Quali coppie di punti di $M = \mathbb{R}^2 \setminus \{0\}$ non hanno una curva minima tra loro?
2. Togli l'origine da $\mathbb{R}^3$ e sia $p = -q \ne 0$. Esiste una curva minima? Quanto vale $d(p, q)$?
3. Togli dal piano il disco chiuso $|x| \le 1$. Ogni coppia di punti ha una curva minima?
:::
