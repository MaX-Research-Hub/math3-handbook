---
title: Tre modelli
source: content/G6-riemann-surfaces/09-uniformization/01-unfm-models.md
source_hash: "c0432226"
translator: agent
reviewed_by: ""
---

La sfera $\mathbb{P}^1$, il piano $\mathbb{C}$ e il disco unitario $\mathbb{D}$ sono le superfici di cui il teorema di questo capitolo ha bisogno. Questa sezione mostra che sono diversi e dà l'idea della dimostrazione.

## I modelli e i loro automorfismi

::: proposition prop:unfm-models (I tre modelli)
1. $\mathbb{P}^1$, $\mathbb{C}$ e $\mathbb{D}$ sono semplicemente connessi (@def:fgrp-simply-connected), e due modelli diversi non sono mai biolomorfi.
2. Il semipiano superiore $H = \{ \operatorname{Im} z > 0 \}$ è biolomorfo a $\mathbb{D}$ con $z \mapsto \frac{z - i}{z + i}$.
3. Ogni automorfismo di $\mathbb{P}^1$ ha un punto fisso. Gli automorfismi di $\mathbb{C}$ senza punto fisso sono le traslazioni $z \mapsto z + b$ con $b \neq 0$.
:::

::: proof
1. La sfera $S^2$ è semplicemente connessa per la @prop:fgrp-sphere. Gli insiemi $\mathbb{C}$ e $\mathbb{D}$ sono convessi, quindi sono semplicemente connessi. Solo $\mathbb{P}^1$ è compatto. Un'applicazione olomorfa $\mathbb{C} \to \mathbb{D}$ è una funzione intera limitata, quindi è costante per il teorema di Liouville (@thm:cif-liouville), e non è biolomorfa.
2. Si ha $|z - i| < |z + i|$ esattamente quando $z$ è più vicino a $i$ che a $-i$, cioè quando $\operatorname{Im} z > 0$. L'inversa è $w \mapsto i \frac{1 + w}{1 - w}$.
3. Usiamo il @thm:rsurf-automorphisms. Un automorfismo di $\mathbb{P}^1$ è un'applicazione di Möbius $\frac{az + b}{cz + d}$. Se $c = 0$, fissa $\infty$. Se $c \neq 0$, l'equazione $c z^2 + (d - a) z - b = 0$ ha una radice in $\mathbb{C}$, e la radice è un punto fisso. Un automorfismo di $\mathbb{C}$ è $az + b$ con $a \neq 0$. Se $a \neq 1$, fissa $\frac{b}{1 - a}$.
:::

::: lean prop:unfm-models
:::

Il piano e il disco sono omeomorfi, per esempio con $z \mapsto z/(1 + |z|)$ da $\mathbb{C}$ su $\mathbb{D}$. Quindi la topologia non li distingue, ma la struttura complessa sì. Il disco ha funzioni olomorfe limitate non costanti, e il piano non ne ha nessuna. Gli automorfismi mostrano la stessa differenza. Quelli di $\mathbb{P}^1$, di $\mathbb{C}$ e di $H$ sono determinati rispettivamente da $3$ numeri complessi, $2$ numeri complessi e $3$ numeri reali.

## L'idea della dimostrazione

Sia $X$ una superficie di Riemann semplicemente connessa. Vogliamo un'applicazione olomorfa iniettiva da $X$ in $\mathbb{P}^1$. Grazie al [[riemann-mapping-theorem|teorema di rappresentazione conforme di Riemann]] (@thm:rmt-riemann-mapping) conosciamo le regioni semplicemente connesse in $\mathbb{C}$, quindi un'applicazione di questo tipo chiude la questione.

Cerchiamo un'applicazione $f$ nel disco con $f(p) = 0$ in un punto $p$ e nessun altro zero. Allora $G = - \log |f|$ è armonica e positiva su $X \setminus \{ p \}$, con un polo logaritmico in $p$. In termini fisici, $G$ è il potenziale di una carica puntiforme in $p$ quando il bordo di $X$ è mantenuto al potenziale $0$. Su $\mathbb{D}$ con $p = 0$ è $- \log |z|$. Quindi cerchiamo prima $G$, e poi ricaviamo $f$ da $G$.

Questo funziona solo se esiste $G$. Su $\mathbb{P}^1$ non esiste, poiché una funzione armonica su una superficie compatta con un singolo polo logaritmico avrebbe una carica senza la carica opposta. Su $\mathbb{C}$ non esiste nemmeno. Il potenziale per il disco $|z| < R$ è $\log(R/|z|)$, che tende a $\infty$ per $R \to \infty$. La Sezione 9.4 dà la dimostrazione. In questi casi usiamo una seconda funzione, il dipolo della Sezione 4.6 con un polo del tipo $1/z$, e otteniamo direttamente un'applicazione in $\mathbb{P}^1$.

Per trovare $G$ servono soluzioni di problemi al bordo su una superficie. Non supponiamo che esista nessuna funzione olomorfa su $X$. L'idea di Perron costruisce funzioni armoniche come inviluppi superiori di funzioni facili da scrivere. Le Sezioni 9.2 e 9.3 le spiegano.

::: check chk:unfm-models
1. Trova un'applicazione biolomorfa dalla striscia $\{ 0 < \operatorname{Im} z < \pi \}$ su $\mathbb{D}$.
2. Dimostra che $\mathbb{C} \setminus \{ 0 \}$ e $\mathbb{D} \setminus \{ 0 \}$ non sono biolomorfi.
3. Trova un automorfismo di $H$ senza punto fisso in $H$, e uno con esattamente uno.
:::
