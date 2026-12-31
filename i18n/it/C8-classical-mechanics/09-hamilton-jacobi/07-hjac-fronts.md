---
title: Fronti d'onda e raggi
source: content/C8-classical-mechanics/09-hamilton-jacobi/07-hjac-fronts.md
source_hash: "00c85aa7"
translator: agent
reviewed_by: ""
---

L'ottica descrive la luce con raggi o con fronti d'onda. L'equazione di Hamilton-Jacobi dà alla meccanica le stesse due immagini [@arnold1989, §46].

## Moti come raggi

Sia $H = \frac12\lvert p \rvert^2 + U(q)$ la funzione hamiltoniana di un sistema naturale. Qui $\langle v, w \rangle$ è la [[riemannian-metric|metrica riemanniana]] per cui $\frac12\langle v, v \rangle$ è l'energia cinetica, chiamata $g$ nel Capitolo 3, e $\lvert p \rvert$ è la lunghezza di un covettore rispetto a essa. Sia $\operatorname{grad}$ il suo gradiente (@def:tlie-gradient). Allora la velocità che appartiene a $p = dS$ è $\operatorname{grad}S$.

::: proposition prop:hjac-fronts (Fronti e raggi)
Sia $S$ una soluzione liscia di $\frac12\lvert dS \rvert^2 + U = E$ su un aperto $V$ con $U < E$.

1. Ogni soluzione di $q' = \operatorname{grad}S(q)$ è un moto con energia $E$, e il suo momento è $dS$. Chiamiamo questi moti i raggi di $S$.
2. I livelli di $S$, cioè i fronti, sono ipersuperfici. I raggi li attraversano ortogonalmente rispetto alla metrica $\langle\cdot, \cdot\rangle$.
3. Sia $g_E$ la metrica di Jacobi (@def:varp-jacobi-metric). Ogni curva in $V$ da $q_0$ a $q_1$ ha $g_E$-lunghezza almeno $S(q_1) - S(q_0)$. Una curva regolare ha proprio questa lunghezza esattamente quando è un raggio, a meno del suo parametro.
:::

::: proof
1. In coordinate $p_i(t) = \partial_iS(q(t))$ e $q'^j = \partial H/\partial p_j$. Deriva $H(q, dS(q)) = E$ rispetto a $q^i$:
$$ \frac{\partial H}{\partial q^i} + \sum_j\frac{\partial H}{\partial p_j}\,\partial_i\partial_jS = 0 , \qquad \text{quindi} \qquad p_i' = \sum_j\partial_i\partial_jS\;q'^j = -\frac{\partial H}{\partial q^i} . $$
2. Vale $\lvert\operatorname{grad}S\rvert^2 = 2(E - U) > 0$, quindi $dS \ne 0$ e i livelli sono ipersuperfici. Se $v$ è tangente a un livello, allora $\langle\operatorname{grad}S, v\rangle = dS(v) = 0$.
3. Per ogni vettore tangente $v$ la disuguaglianza di Cauchy-Schwarz dà
$$ dS(v) = \langle\operatorname{grad}S, v\rangle \le \sqrt{2(E - U)}\,\lvert v \rvert = \lvert v \rvert_{g_E} . $$ {#eq:hjac-calibration}
Integra lungo la curva. Per $v \ne 0$ l'uguaglianza vale esattamente quando $v$ è un multiplo positivo di $\operatorname{grad}S$.
:::

La parte 3 è il legame con Maupertuis. Per il @thm:varp-jacobi-metric i moti di energia $E$ sono stazionari per la lunghezza $g_E$, cioè l'azione ridotta. Qui un raggio è persino la curva più breve in $V$ tra i suoi estremi. Serve però una $S$ liscia su tutto $V$. Dove i raggi si incrociano, una $S$ di questo tipo non esiste, e un moto può non essere il più breve.

::: pitfall pit:hjac-normal (Ortogonale rispetto a quale metrica?)
Il momento $dS$ è un covettore, mentre la velocità è un vettore. Per un punto materiale con una sola massa hanno la stessa direzione, e i raggi sono normali ai fronti nel senso usuale. Per $H = \frac12(p_1^2 + \frac14p_2^2)$, con due corpi su una retta di masse $1$ e $4$, prendi $S = q^1 + 2q^2$. I fronti sono le rette $q^1 + 2q^2 = \text{const}$, con normale $(1, 2)$ nel piano di $q^1$, $q^2$. Ma la velocità è $(1, \frac12)$.
:::

## Principio di Huygens

Come si trova il fronte $S = s + \delta$ a partire dal fronte $S = s$? Prendi un punto $q_0$ del primo fronte. Per la parte 3, ogni punto alla distanza $g_E$ minore di $\delta$ da $q_0$, misurata lungo curve in $V$, soddisfa $S < s + \delta$. Il raggio da $q_0$ raggiunge il nuovo fronte esattamente alla distanza $\delta$. Così la piccola sfera di raggio $\delta$ centrata in $q_0$ tocca il nuovo fronte nell'estremo di questo raggio e non lo attraversa.

Questo è il principio di Huygens per un moto di energia fissata: il nuovo fronte è l'inviluppo delle sfere centrate nei punti del vecchio fronte. Servono un $\delta$ piccolo e un pezzo compatto del vecchio fronte, in modo che tutto resti dentro $V$. Nella metrica $\langle\cdot, \cdot\rangle$ il raggio delle sfere è circa $\delta/\sqrt{2(E - U)}$ e varia da punto a punto. La @fig:hjac-fronts le mostra in un campo uniforme.

::: figure fig:hjac-fronts {fig=c8-hjac-fronts width=0.8}
Costruzione di Huygens per una massa unitaria in $U = y$ con $E = 1$. Dai punti del fronte $S = 0$ (curva nera inferiore) partono le curve della distanza $g_E$ pari a $0.3$. Toccano il fronte $S = 0.3$ (in colore). Più in alto il corpo è più lento, e le curve sono più grandi.
:::

La funzione $S - Et$ risolve l'equazione con il tempo, e i suoi livelli si muovono. Un livello passa da un fronte al successivo nel tempo $\delta/E$ se $E > 0$. Quindi i livelli si muovono con velocità $E/\sqrt{2(E - U)}$, rapida dove il corpo è lento.

::: check chk:hjac-fronts
1. Trova i fronti e i raggi di $S = \sqrt{2E}\,\lvert q \rvert$ per una massa unitaria libera nel piano senza l'origine.
2. Sia $E = 1$ e $U = y$ per una massa unitaria nel piano. Qual è il raggio usuale di una piccola circonferenza di $g_E$-raggio $0.1$ con centro in $(0, 0)$ e in $(0, \frac12)$, al primo ordine?
3. Le circonferenze massime su una sfera a partire dal polo nord sono i raggi di $S =$ distanza dal polo. Su quale insieme $V$ la $S$ è liscia, e che cosa dice lì la parte 3 della @prop:hjac-fronts?
:::
