---
title: Il birapporto
source: content/G2-classical-geometry/09-projective-maps/03-pmap-cross-ratio.md
source_hash: "3c45df40"
translator: agent
reviewed_by: ""
---

Una trasformazione proiettiva può portare tre punti di una retta in tre punti qualsiasi di un'altra, come mostra la @sec:pmap-perspectivities. Quindi tre punti non hanno un invariante, ma quattro punti ne hanno uno.

Sia $L$ una retta di $\mathbf{P}^2(F)$, cioè $L = \mathbf{P}(W)$ per un sottospazio $W$ di dimensione $2$. Fissiamo una base di $W$. Per i vettori $x = (x_1, x_2)$ e $y = (y_1, y_2)$ di $W$ in questa base, poniamo
$$|x\, y| = x_1 y_2 - x_2 y_1.$$
Questo è il [[determinant|determinante]] delle due colonne di coordinate. È $0$ esattamente quando $[x] = [y]$.

::: definition def:pmap-cross-ratio (Birapporto)
Siano $A = [a]$, $B = [b]$, $C = [c]$ e $D = [d]$ punti di una retta, con $A$, $B$, $C$ distinti e $D \ne A$. Il loro **birapporto** è
$$(A, B; C, D) = \frac{|c\, a|\, |d\, b|}{|c\, b|\, |d\, a|}.$$
:::

::: lean def:pmap-cross-ratio
:::

::: lemma lem:pmap-cross-ratio-coordinates (Il birapporto in coordinate)
Il birapporto non dipende dai vettori $a, b, c, d$ né dalla base di $W$. Se un punto di $L$ è $[t : 1]$ con $t \in F$, oppure $\infty = [1 : 0]$, allora
$$(A, B; C, D) = \frac{(c - a)(d - b)}{(c - b)(d - a)},$$
dove i fattori che contengono $\infty$ vengono omessi.
:::

::: proof
Ognuno di $a$, $b$, $c$, $d$ compare una volta al numeratore e una volta al denominatore. Quindi un fattore $\lambda \ne 0$ su un vettore si cancella. Un cambio di base con matrice $M$ moltiplica ogni $|x\, y|$ per $\det M$, e anche questi fattori si semplificano. Per $x = (s, 1)$ e $y = (t, 1)$ si ottiene $|x\, y| = s - t$, il che dà la formula. Se $a = (1, 0)$, allora $|c\, a| = |d\, a| = -1$, e questi due fattori si semplificano. Gli altri casi sono analoghi.
:::

::: lean lem:pmap-cross-ratio-coordinates
:::

Con $A = \infty$, $B = 0$ e $C = 1$, la formula dà $(\infty, 0; 1, d) = d$. Quindi il birapporto è la coordinata di $D$ nel sistema di coordinate che porta $A$, $B$, $C$ in $\infty$, $0$, $1$. In particolare $(A, B; C, B) = 0$ e $(A, B; C, C) = 1$.

Un'applicazione $\varphi \colon \mathbf{P}(W) \to \mathbf{P}(W')$ tra rette è proiettiva quando $\varphi([w]) = [Tw]$ per una biiezione lineare $T \colon W \to W'$. Una trasformazione proiettiva del piano, ristretta a una retta, è un'applicazione di questo tipo.

::: theorem thm:pmap-cross-ratio-invariant (Le trasformazioni proiettive conservano il birapporto)
Sia $\varphi$ una trasformazione proiettiva tra rette. Allora $(\varphi A, \varphi B; \varphi C, \varphi D) = (A, B; C, D)$.
:::

::: proof
Calcoliamo il birapporto di $A$, $B$, $C$, $D$ in una base $u_1, u_2$ di $W$, e quello delle immagini nella base $Tu_1, Tu_2$ di $W'$. Il vettore $Tx$ ha le stesse coordinate nella seconda base che ha $x$ nella prima. Quindi i quattro determinanti sono gli stessi.
:::

::: lean thm:pmap-cross-ratio-invariant
:::

Poiché $D \mapsto (A, B; C, D)$ è una coordinata su $L$, due punti $D$ e $D'$ con lo stesso birapporto coincidono.

## I sei valori

Ci sono $24$ ordini di quattro punti. Danno al massimo sei valori.

::: theorem thm:pmap-six-values (Permutazioni del birapporto) {lean="none: this library has not stated it yet"}
Siano $A$, $B$, $C$, $D$ quattro punti distinti di una retta con $(A, B; C, D) = \lambda$. Allora $\lambda \ne 0, 1$, e
$$(B, A; C, D) = \frac{1}{\lambda}, \qquad (A, C; B, D) = 1 - \lambda, \qquad (B, A; D, C) = (C, D; A, B) = \lambda.$$
I $24$ ordini danno i sei valori $\lambda$, $1/\lambda$, $1 - \lambda$, $1/(1 - \lambda)$, $(\lambda - 1)/\lambda$ e $\lambda/(\lambda - 1)$.
:::

::: proof
I valori $0$ e $1$ si ottengono solo per $D = B$ e $D = C$. Scambiare $A$ e $B$ inverte la frazione della @def:pmap-cross-ratio. Per $(C, D; A, B)$ ogni determinante cambia segno, e i segni si semplificano. Per la seconda formula si usa l'identità
$$|a\, b|\,|c\, d| - |a\, c|\,|b\, d| + |a\, d|\,|b\, c| = 0.$$
Il suo primo membro è lineare in $d$. È $0$ per $d = a$ e per $d = b$, quindi è $0$ per ogni $d$. Dividiamo per $|c\, b|\,|d\, a|$ e usiamo $|x\, y| = -|y\, x|$: questo dà $(A, C; B, D) = 1 - \lambda$.

Gli scambi $(A B)$ e $(B C)$ danno $\lambda \mapsto 1/\lambda$ e $\lambda \mapsto 1 - \lambda$. Generano tutti gli ordini di $A$, $B$, $C$. Gli ordini che mantengono $\lambda$ includono gli scambi doppi, e con essi si raggiungono tutti i $24$ ordini. Le due applicazioni generano un gruppo di sei applicazioni, il che dà i sei valori.
:::

## Quaterne armoniche

Il valore $-1$ è speciale, perché è l'inverso di sé stesso.

::: definition def:pmap-harmonic (Quaterna armonica)
Quattro punti distinti $A$, $B$, $C$, $D$ di una retta formano una **quaterna armonica** quando $(A, B; C, D) = -1$. Allora $D$ è il coniugato armonico di $C$ rispetto ad $A$ e $B$.
:::

::: lean def:pmap-harmonic
:::

Per il @thm:pmap-six-values, anche $(B, A; C, D) = -1$, quindi conta la coppia $\{A, B\}$, non il suo ordine. In [[characteristic|caratteristica]] $2$ (@def:fld-characteristic), $-1 = 1$, e una quaterna armonica richiederebbe $D = C$. In quel caso, quindi, la definizione è vuota.

::: example ex:pmap-midpoint (Il punto medio e l'infinito)
Sia $\operatorname{char} F \ne 2$. Sulla retta di una carta, sia $M$ il punto medio di $A$ e $B$, quindi $m = (a + b)/2$. Allora
$$(A, B; M, \infty) = \frac{m - a}{m - b} = \frac{(b - a)/2}{(a - b)/2} = -1.$$
Quindi il punto medio è il coniugato armonico del punto all'infinito. Una trasformazione proiettiva conserva le quaterne armoniche, anche quando sposta il punto all'infinito.
:::

Un **quadrangolo completo** è un insieme di quattro punti $P$, $Q$, $R$, $S$, a tre a tre non allineati, con le sei rette che li uniscono. I suoi punti diagonali sono $PQ \cap RS$, $PR \cap QS$ e $PS \cap QR$.

::: proposition prop:pmap-complete-quadrilateral (La proprietà armonica del quadrangolo) {lean="none: this library has not stated it yet"}
Sia $\operatorname{char} F \ne 2$, e sia $PQRS$ un quadrangolo completo. Siano $A = PQ \cap RS$ e $B = PS \cap QR$. La retta $AB$ incontra $PR$ in $C$ e $QS$ in $D$. Allora $(A, B; C, D) = -1$.
:::

::: proof
I quattro punti formano un riferimento. Per il @thm:pmap-frame e il @thm:pmap-cross-ratio-invariant, possiamo prendere $P = [1 : 0 : 0]$, $Q = [0 : 1 : 0]$, $R = [0 : 0 : 1]$ e $S = [1 : 1 : 1]$. I prodotti vettoriali del @thm:rpp-join-meet danno $A = [1 : 1 : 0]$ e $B = [0 : 1 : 1]$. La retta $AB$ è $x - y + z = 0$. Incontra $PR$, la retta $y = 0$, in $C = [1 : 0 : -1]$, e $QS$, la retta $x = z$, in $D = [1 : 2 : 1]$. Con $a = (1, 1, 0)$ e $b = (0, 1, 1)$ come base della retta, si ha $c = a - b$ e $d = a + b$, con le coordinate $(1, -1)$ e $(1, 1)$. Quindi
$$(A, B; C, D) = \frac{|c\, a|\,|d\, b|}{|c\, b|\,|d\, a|} = \frac{1 \cdot 1}{1 \cdot (-1)} = -1.$$
:::

La @fig:pmap-harmonic dà una costruzione di $D$ a partire da $A$, $B$, $C$ con la riga e senza compasso. L'@exr:pmap-fourth-harmonic chiede i dettagli. In caratteristica $2$ la dimostrazione dà $C = D$, quindi i tre punti diagonali sono allineati. Questo è il piano di Fano dell'@exr:rpp-fano-axiom.

::: figure fig:pmap-harmonic {fig=g2-pmap-harmonic width=0.75}
Il quadrangolo completo $PQRS$. I suoi lati si incontrano in $A = PQ \cap RS$ e $B = PS \cap QR$. Le diagonali $PR$ e $QS$ incontrano la retta $AB$ in $C$ e $D$, e $(A, B; C, D) = -1$.
:::

::: check chk:pmap-cross-ratio
1. Calcola $(0, \infty; 1, 3)$ e $(1, 2; 3, 4)$ sulla retta reale.
2. Se $(A, B; C, D) = 3$, trova $(A, C; B, D)$ e $(B, A; C, D)$.
3. Trova il coniugato armonico di $0$ rispetto a $1$ e $-1$.
:::
