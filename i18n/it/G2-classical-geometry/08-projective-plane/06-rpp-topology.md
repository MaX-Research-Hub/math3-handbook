---
title: La topologia del piano proiettivo reale
source: content/G2-classical-geometry/08-projective-plane/06-rpp-topology.md
source_hash: "c57e486f"
translator: agent
reviewed_by: ""
---

Il piano proiettivo reale $\mathbb{RP}^2$ è una superficie, e la sua forma differisce da quella del piano. In questa sezione la descriviamo con figure e cammini. Un corso di topologia rende preciso l'incollaggio con la topologia quoziente.

## Un disco con il bordo incollato

Ogni retta per $0$ in $\mathbb{R}^3$ incontra la sfera unitaria $S^2$ in due punti opposti $v$ e $-v$. Quindi un punto di $\mathbb{RP}^2$ è una coppia di punti antipodali di $S^2$, e $\mathbb{RP}^2$ è la sfera con ogni punto incollato al suo antipodo. Un cammino in $\mathbb{RP}^2$ è un cammino nella sfera, considerato a meno di questo incollaggio.

Ogni coppia $\{ v, -v \}$ ha un punto nell'emisfero superiore chiuso $z \ge 0$ della sfera. Se $z \ne 0$ ne ha uno solo, se $z = 0$ ne ha due, sull'equatore. Proiettiamo l'emisfero superiore chiuso in verticale sul disco $x^2 + y^2 \le 1$. Allora $\mathbb{RP}^2$ è il disco chiuso in cui ogni punto del bordo $P$ è incollato al punto del bordo opposto $P'$, come nella @fig:rpp-disc-model.

::: figure fig:rpp-disc-model {fig=g2-rpp-disc-model width=0.5}
$\mathbb{RP}^2$ come un disco con punti opposti del bordo incollati. La striscia colorata lungo un diametro ha le due estremità incollate con un mezzo giro, come indicano le frecce, quindi è un nastro di Möbius. La semiellisse, in colore, unisce due punti incollati $P$ e $P'$ ed è una retta chiusa di $\mathbb{RP}^2$.
:::

In questa immagine la retta $z = 0$ è la circonferenza del bordo, in cui i punti opposti sono incollati. Una retta per il centro del disco è un diametro con le due estremità incollate. Ogni altra retta è metà di un'ellisse che tocca il bordo in due punti opposti. Ogni retta è un laccio chiuso, e due rette qualsiasi si intersecano esattamente una volta.

## Una retta non separa

In $\mathbb{R}^2$ una retta divide il piano in due lati. In $\mathbb{RP}^2$ no.

::: proposition prop:rpp-line-not-separating (Una retta non separa il piano proiettivo) {lean="none: the proof needs paths in the real projective plane, and it is long"}
Sia $\ell$ una retta di $\mathbb{RP}^2$. Due punti qualsiasi non appartenenti a $\ell$ sono uniti da un cammino in $\mathbb{RP}^2$ che non incontra $\ell$.
:::

::: proof
La retta $\ell$ è un piano per $0$ in $\mathbb{R}^3$. Una rotazione di $\mathbb{R}^3$ lo manda nel piano $z = 0$, e una rotazione manda la sfera in sé stessa e le coppie antipodali in coppie antipodali. Quindi possiamo supporre che $\ell$ sia la retta $z = 0$. Il suo complemento è la carta affine della @def:rpp-affine-chart, i punti $[x : y : 1]$. Due punti di questo tipo $[x_0 : y_0 : 1]$ e $[x_1 : y_1 : 1]$ sono uniti dal cammino
$$t \mapsto [(1 - t)x_0 + tx_1 : (1 - t)y_0 + ty_1 : 1], \qquad 0 \le t \le 1,$$
i cui punti hanno tutti ultima coordinata $1$. Sulla sfera questo è un cammino nell'emisfero superiore aperto.
:::

Due rette separano $\mathbb{RP}^2$. Per le rette $z = 0$ e $x = 0$, il complemento è l'insieme dei punti $[x : y : 1]$ con $x \ne 0$, che si divide in due semipiani. Un cammino tra due punti in lati diversi, nella carta, deve attraversare $x = 0$, e un cammino che esce dalla carta incontra $z = 0$.

## La nastro di Möbius

Prendiamo la striscia $|y| \le \frac{1}{2}$ nel disco, attorno al diametro $y = 0$. Le sue estremità sono due archi della circonferenza del bordo, e l'incollaggio $(x, y) \mapsto (-x, -y)$ manda un'estremità sull'altra con un mezzo giro. Una striscia le cui estremità sono incollate con un mezzo giro è un nastro di Möbius.

Quindi ogni retta di $\mathbb{RP}^2$ ha un intorno che è un nastro di Möbius. Cammina una volta lungo la retta $y = 0$ con una piccola freccia che punta al lato $y > 0$. Quando torni al punto di partenza, la freccia punta al lato $y < 0$. Quindi la retta ha un solo lato, il che spiega di nuovo la @prop:rpp-line-not-separating. Una superficie che contiene un nastro di Möbius non è orientabile, quindi $\mathbb{RP}^2$ non è orientabile. Il resto del disco è formato dalle due calotte $|y| \ge \frac{1}{2}$, e l'incollaggio li unisce lungo gli archi del bordo in un unico disco. Quindi $\mathbb{RP}^2$ è un nastro di Möbius e un disco incollati lungo i loro bordi.

## Una conica e il suo interno

La conica $x^2 + y^2 = z^2$ è la circonferenza unitaria nella carta $z \ne 0$. Non incontra la retta $z = 0$. Il suo interno, i punti con $x^2 + y^2 < z^2$, è un disco aperto della carta. Il suo esterno, i punti con $x^2 + y^2 > z^2$, contiene tutta la retta $z = 0$, ed è un nastro di Möbius. Quindi una conica separa $\mathbb{RP}^2$, ma i suoi due lati hanno forme diverse. Il Capitolo 9 mostra che tutte le coniche reali non degeneranti con punti sono equivalenti in $\mathbb{RP}^2$, quindi ciascuna ha per interno un disco e per esterno un nastro di Möbius.

::: check chk:rpp-topology
1. Nel modello a disco, quale punto è incollato al punto del bordo $(\frac{3}{5}, \frac{4}{5})$?
2. La retta $y = 0$ separa il complemento della retta $z = 0$ in $\mathbb{RP}^2$? Separa $\mathbb{RP}^2$?
3. Il punto $[3 : 4 : 1]$ è interno o esterno alla conica $x^2 + y^2 = z^2$? E $[1 : 0 : 0]$?
:::
