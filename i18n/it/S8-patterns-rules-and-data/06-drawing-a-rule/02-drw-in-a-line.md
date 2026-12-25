---
title: Punti su una linea retta
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/02-drw-in-a-line.md
source_hash: "78851bc8"
translator: agent
reviewed_by: ""
---

Perché i punti di $3n + 1$ stanno su una linea retta? Cammina da ogni punto al successivo. La @fig:drw-stairs mostra questo cammino. Da $(1, 4)$ a $(2, 7)$ vai di 1 in orizzontale e di 3 in verticale. Da $(2, 7)$ a $(3, 10)$ vai di nuovo di 1 in orizzontale e di 3 in verticale. Tutti i passi del cammino sono uguali.

::: figure fig:drw-stairs {fig=s8-drw-stairs width=0.8}
I punti di $3n + 1$ con una scala da un punto all'altro. Ogni gradino va di 1 in orizzontale e di 3 in verticale, quindi tutti i gradini sono uguali e i punti stanno su una linea retta.
:::

::: proposition prop:drw-stairs (Il gradino sempre uguale)
Prendi la regola «$\times d$, poi $+ c$». Segna i suoi punti per le entrate 0, 1, 2, 3 e così via. Da ogni punto al successivo vai di 1 in orizzontale e di $d$ in verticale. Quindi tutti i gradini sono uguali e i punti stanno su una linea retta.
:::

::: proof (Perché funziona)
Quando l'entrata aumenta di 1, l'uscita aumenta di $d$ (@prop:iro-goes-up). Quindi il cammino da un punto al successivo è di 1 in orizzontale e di $d$ in verticale, per ogni punto. Gradini uguali salgono nello stesso modo, quindi la linea da un punto al successivo ha sempre la stessa direzione. I punti stanno su una linea retta.
:::

Un $d$ più grande dà gradini più alti, quindi la linea è più ripida. Il numero $c$ è l'uscita per l'entrata 0. Ti dice dove la linea incontra la linea dei numeri verticale.

::: example ex:drw-where-start (Dove comincia la linea)
Per la regola $2n + 5$, l'uscita per 0 è 5. Quindi la linea incontra la linea dei numeri verticale in $(0, 5)$. Ogni gradino va di 1 in orizzontale e di 2 in verticale: i punti successivi sono $(1, 7)$ e $(2, 9)$.
:::

Non tutte le regole danno una linea retta. I numeri quadrati 1, 4, 9, 16 del Capitolo 2 aumentano di 3, poi di 5, poi di 7. I loro gradini diventano sempre più alti, quindi i loro punti si curvano verso l'alto, come mostra la @fig:drw-curve.

::: figure fig:drw-curve {fig=s8-drw-curve width=0.8}
I punti di $3n + 1$ (pallini pieni) stanno su una linea. I punti dei numeri quadrati (cerchietti) salgono di 3, 5 e 7, e si curvano verso l'alto.
:::

::: pitfall pit:drw-not-line (Una regola che non è di questa forma)
Ben segna i punti $(1, 1)$, $(2, 4)$, $(3, 9)$ e $(4, 16)$ e disegna una linea retta per i primi due. Gli altri punti non ci stanno sopra. Guarda prima i gradini: se non sono tutti uguali, i punti non stanno su una linea retta.
:::

::: check chk:drw-in-a-line
1. Segna i punti di $2n + 1$ per le entrate da 0 a 4. Quanto è alto ogni gradino?
2. Dove la linea di $4n + 3$ incontra la linea dei numeri verticale?
3. Una tabella ha uscite 2, 5, 9, 14 per le entrate 1, 2, 3, 4. I suoi punti stanno su una linea retta? Spiega.
:::
