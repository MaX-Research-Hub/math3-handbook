---
title: Contare le funzioni con poli assegnati
source: content/G6-riemann-surfaces/06-riemann-roch/01-rroc-examples.md
source_hash: "c2d6dc07"
translator: agent
reviewed_by: ""
---

Scegli un punto $\infty$ su una superficie di Riemann compatta e ammetti poli solo lì, di ordine al più $n$. Il numero di funzioni indipendenti cresce con $n$. In tre esempi lo conosciamo per ogni $n$.

In questo capitolo $X$ è una superficie di Riemann compatta di genere $g$, e $K$ è un divisore canonico su $X$.

## Tre tabelle

Su $\mathbb{P}^1$ lo spazio $L(n \infty)$ è formato dai polinomi di grado al più $n$ (@prop:divl-sphere-spaces). Su un toro $\mathbb{C}/\Lambda$ le funzioni $1, \wp, \wp', \dots$ generano $L(n [0])$ (@prop:divl-torus-spaces). Su $y^2 = x^5 - 1$, una superficie di genere $2$, i monomi $x^i y^j$ con $j \leq 1$ e $2i + 5j \leq n$ formano una base di $L(n \infty)$ (@prop:divl-hyperelliptic-basis). Le dimensioni sono queste.

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $l(n \infty)$ su $\mathbb{P}^1$, $g = 0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ |
| $l(n [0])$ su $\mathbb{C}/\Lambda$, $g = 1$ | $1$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| $l(n \infty)$ su $y^2 = x^5 - 1$, $g = 2$ | $1$ | $1$ | $2$ | $2$ | $3$ | $4$ | $5$ |

Nella prima riga $l(D) - \deg D$ è sempre $1$. Nella seconda riga è $1$ per $n = 0$ e $0$ per $n \geq 1$. Nella terza riga è $1, 0, 0, -1, -1, -1, -1$. In ogni riga si stabilizza a $1 - g$. Quindi il genere, un numero di topologia, si può leggere dalle funzioni. La dimensione $l(D)$ non è mai minore di $\deg D + 1 - g$ nelle tabelle, e l'eccesso
$$ l(D) - (\deg D + 1 - g) $$ {#eq:rroc-excess}
è $2, 1, 1, 0, 0, 0, 0$ nella terza riga. È grande per $n$ piccolo e $0$ per $n$ grande.

## Il grado non basta

Su $\mathbb{P}^1$ il numero $l(D)$ dipende solo da $\deg D$. Su un toro questo vale per $\deg D \neq 0$. In genere $2$ non vale nemmeno per gradi maggiori.

::: example ex:rroc-degree-two (Grado 2 in genere 2)
Su $y^2 = x^5 - 1$ sia $Q_0 = (1, 0)$. La funzione $x$ appartiene a $L(2 \infty)$, quindi $l(2 \infty) = 2$. Calcoliamo $l(Q_0 + \infty)$. La funzione $x - 1$ ha uno zero di ordine $2$ in $Q_0$ e un polo di ordine $2$ in $\infty$. Per $f \in L(Q_0 + \infty)$ il prodotto $f \cdot (x - 1)$ non ha poli fuori da $\infty$, ha un polo di ordine al più $3$ in $\infty$ e uno zero in $Q_0$. Per la tabella è $a + b x$ con $a, b \in \mathbb{C}$, e $a + b = 0$. Quindi $f \cdot (x - 1) = b (x - 1)$, e $f = b$ è costante. Perciò $l(Q_0 + \infty) = 1$, benché $2 \infty$ e $Q_0 + \infty$ abbiano lo stesso grado.
:::

Quindi una formula per $l(D)$ ha bisogno di un secondo termine che veda di $D$ più del suo grado. Nella tabella questo termine è $0$ per grado grande.

## Il conteggio di Riemann

Nel 1857 Riemann contò le costanti in una funzione con poli assegnati. Siano $p_1, \dots, p_m$ punti distinti di $X$, e ammetti un polo semplice in ognuno. Sia $\sigma_i$ un differenziale con un polo doppio in $p_i$, residuo $0$, e nessun altro polo (@thm:hodg-singularities), e siano $\omega_1, \dots, \omega_g$ una base di $\Omega(X)$. Se $f$ ha al più i poli ammessi, allora
$$ df = c_1 \sigma_1 + \dots + c_m \sigma_m + b_1 \omega_1 + \dots + b_g \omega_g $$ {#eq:rroc-riemann-count}
con numeri $c_i$ e $b_j$, perché il secondo membro si può scegliere con i poli di $df$, e la differenza è olomorfa. Viceversa il secondo membro è $df$ di una funzione $f$ esattamente quando i suoi $2g$ periodi sono $0$. Le costanti $c_i$, $b_j$ e la costante di integrazione sono $m + g + 1$ numeri, e i periodi danno $2g$ equazioni lineari. Quindi almeno
$$ m + g + 1 - 2g = m + 1 - g $$
costanti restano libere. Il conteggio è esatto quando le equazioni sono indipendenti. Non è detto che lo siano, e allora restano libere più costanti. Il numero di equazioni dipendenti è il secondo termine.

La Sezione 6.2 fa questo conteggio per ogni divisore effettivo. Le Sezioni 6.3 e 6.4 identificano il secondo termine. È $l(K - D)$. La risposta è il teorema di Riemann-Roch
$$ l(D) - l(K - D) = \deg D + 1 - g , $$
valido per ogni divisore $D$ su $X$. Su $y^2 = x^5 - 1$ si può prendere $K = 2 \infty$ (@eq:divl-dx). Allora $l(K - n \infty) = l((2 - n) \infty)$ è $2, 1, 1, 0, 0, \dots$ per $n = 0, 1, 2, 3, 4, \dots$, che è l'elenco degli eccessi.

::: check chk:rroc-examples
1. Su un toro, trova l'eccesso @eq:rroc-excess per $D = n [0]$ con $n \geq 0$, e confrontala con $l(-n [0])$.
2. Su $y^2 = x^5 - 1$ dimostra che $l(Q_0 + Q_1) = 1$ per due punti distinti $Q_0, Q_1$ con $y = 0$. Moltiplica per $(x - x(Q_0))(x - x(Q_1))$.
3. Nel conteggio di Riemann prendi $m = 1$ e $g = 1$. Quante delle $2$ equazioni di periodo sono indipendenti su un toro?
:::
