---
title: "Collegamento: moto browniano"
source: content/N9-partial-differential-equations/04-green-poisson/09-pgn-link-p4.md
source_hash: "451c04b3"
translator: agent
reviewed_by: ""
---

Questa sezione interpreta la soluzione del problema di Dirichlet come una media su cammini casuali.

## Il punto di uscita {#sec:pgn-p4-link link=P4}

P3, *Teoria della probabilità*, costruisce il moto browniano sulla retta, e P4, *Processi stocastici*, lo studia in $\mathbb{R}^n$. Una particella parte da un punto $x$ di un aperto limitato $U$ e si muove in modo casuale, senza una direzione preferita. Il suo cammino è continuo e con probabilità $1$ esce da $U$ a un certo istante. Sia $X$ il punto di $\partial U$ in cui esce per la prima volta da $U$. Per una funzione continua $g$ su $\partial U$ poni
$$ u(x) = \mathbb{E}\big[ g(X) \big] \qquad \text{per il punto di partenza } x . $$ {#eq:pgn-exit}

Questa funzione è armonica. Sia $\bar B(x, r) \subset U$. Uscendo, la particella attraversa prima la sfera $\partial B(x, r)$. Per simmetria il punto di attraversamento è distribuito uniformemente sulla sfera. Da lì il moto ricomincia da capo. Quindi $u(x)$ è la media dei valori $u(y)$ sulla sfera, e questa è la proprietà del valor medio. La dimostrazione richiede la proprietà di Markov forte, e [@morters2010, Capitolo 3] la dà. Kakutani trovò questa connessione nel 1944 [@kakutani1944].

In un punto di bordo regolare $x_0$ la funzione assume il valore $g(x_0)$: una particella che parte vicino a $x_0$ esce da $U$ vicino a $x_0$ con probabilità vicina a $1$. Al centro della palla forata questo non vale, perché in $\mathbb{R}^n$ con $n \ge 2$ il cammino incontra un dato punto diverso dal punto di partenza con probabilità $0$. Quindi il valore $g(0)$ non ha influenza. La punta della spina di Lebesgue è analoga: il cammino vicino alla punta manca la spina sottile con probabilità non piccola.

Per una palla, il @thm:pgn-dirichlet-ball ora dice che il nucleo di Poisson $K(x, y)$ è la densità del punto di uscita $X$ rispetto a $dS$. Per il problema all'inizio del capitolo questo significa: una particella che parte dall'asse all'altezza $\frac12$ esce dalla palla unitaria attraverso l'emisfera superiore con probabilità $0.8292$. Anche la funzione di Green ha un significato. Per il moto con generatore $\Delta$, il numero $\int_A G(x, y) \, dy$ è il tempo medio che la particella trascorre in $A \subset U$ prima di uscire da $U$.

::: check chk:pgn-p4-link
1. Una particella parte da $x$ nel guscio $1 < |x| < 2$ di $\mathbb{R}^3$. Con quale probabilità raggiunge prima la sfera interna?
2. Sia $u(x)$ il tempo medio finché una particella con generatore $\Delta$ esce dalla palla unitaria di $\mathbb{R}^3$. Quale equazione risolve $u$, e quanto vale $u(0)$?
:::
