---
title: Un twist
source: content/G17-geometric-group-theory/10-mapping-class-groups/01-mcgs-opening.md
source_hash: "04bcb31c"
translator: agent
reviewed_by: ""
---

Sia $S^1 = \mathbb{R}/\mathbb{Z}$ e sia $A = S^1 \times [0, 1]$ l'anello. Lo incorporiamo nel piano con $(\theta, t) \mapsto (t + 1)e^{2\pi i\theta}$, così $t = 0$ è la circonferenza interna. L'applicazione
$$ T \colon A \to A, \qquad T(\theta, t) = (\theta + t,\ t) $$ {#eq:mcgs-model-twist}
è un omeomorfismo. Fissa ogni punto con $t = 0$, e anche ogni punto con $t = 1$, perché $\theta + 1 = \theta$ in $S^1$. Il segmento $\{ \theta \} \times [0, 1]$ va in una spirale. Dalla circonferenza interna verso l'esterno l'angolo cresce, quindi la spirale gira a sinistra. Anche se vieni dall'esterno giri a sinistra: l'angolo diminuisce mentre cammini verso il centro.

::: example ex:mcgs-winding (Niente annulla il twist)
Supponi che una famiglia continua di applicazioni $f_s \colon A \to A$ porti da $f_0 = \mathrm{id}$ a $f_1 = T$, e che ogni $f_s$ fissi tutti i punti di bordo. Segui il segmento $\{ 0 \} \times [0, 1]$. La sua immagine con $f_s$ è un cammino da $(0, 0)$ a $(0, 1)$. Lungo questo cammino l'angolo cresce di un intero $n_s$, che dipende continuamente da $s$, quindi è costante. Ma $n_0 = 0$ e $n_1 = 1$, una contraddizione.

Se i punti della circonferenza esterna possono muoversi, la famiglia $f_s(\theta, t) = (\theta + st, t)$ annulla il twist.
:::

Allo stesso modo a $T^k$ corrisponde l'intero $k$. Nella Sezione 10.3 dimostriamo che questo intero determina tutto sull'anello. Su una superficie chiusa riconosciamo un twist da quello che fa alle curve, quindi prima confrontiamo le curve.

::: check chk:mcgs-opening
1. Che cosa fa $T^{-1}$ a un segmento che percorri a partire dalla circonferenza esterna?
2. Quale intero corrisponde all'applicazione $(\theta, t) \mapsto (\theta + 3t^2, t)$?
:::
