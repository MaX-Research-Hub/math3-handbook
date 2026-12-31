---
title: L'ultimo teorema di Fermat
source: content/T1-elementary-number-theory/09-diophantine/06-dio-flt.md
source_hash: "2f53e405"
translator: agent
reviewed_by: ""
---

Attorno al 1637 Fermat lesse il problema di Diofanto che chiede di decomporre un quadrato in due quadrati. Sul margine della sua copia scrisse che un cubo non si può decomporre in due cubi, né una potenza superiore in due potenze dello stesso tipo. Aggiunse di avere una dimostrazione meravigliosa, ma che il margine era troppo stretto per contenerla. Suo figlio pubblicò la nota in un'edizione di Diofanto nel 1670 [@weil1984].

::: definition def:dio-flt (Ultimo teorema di Fermat)
L'**ultimo teorema di Fermat** è l'enunciato che per ogni intero $n \geq 3$ l'equazione $x^n + y^n = z^n$ non ha soluzioni in interi positivi.
:::

Non si conosce nessuna dimostrazione di Fermat per un $n$ generale. La sua dimostrazione per $n = 4$ è la discesa del @thm:dio-fermat-four. Per la @prop:dio-flt4 basta trattare il caso $n = 4$ e i primi dispari $n = p$. Se $p \mid n$, una soluzione per $n$ ne dà una per $p$, con $x^{n/p}$, $y^{n/p}$, $z^{n/p}$.

La @fig:dio-flt-history mostra i passaggi principali nei 358 anni successivi.

::: figure fig:dio-flt-history {fig=t1-dio-flt-history width=0.95}
Una cronologia dell'ultimo teorema di Fermat, non in scala. Il caso di Eulero $n = 3$ è nella sua Algebra [@euler1770], i primi regolari di Kummer sono in [@kummer1850], e la dimostrazione finale è in [@wiles1995; @taylorwiles1995].
:::

## Esponenti singoli

Eulero trattò il caso $n = 3$ nella sua Algebra del 1770 [@euler1770]. La sua dimostrazione è una discesa tra i numeri della forma $a + b\sqrt{-3}$. Usa, senza dimostrarlo, un fatto sui cubi di questa forma che richiede la fattorizzazione unica degli interi di $\mathbb{Q}(\sqrt{-3})$. Quel fatto è vero, e il ragionamento di Eulero si può completare. Attorno al 1825 Dirichlet e Legendre risolsero il caso $n = 5$, e nel 1839 Lamé risolse il caso $n = 7$. Ogni nuovo esponente richiedeva idee nuove e dimostrazioni più lunghe.

## Kummer e gli interi ciclotomici

Per un primo dispari $p$ sia $\zeta \neq 1$ una radice $p$-esima complessa dell'unità. Allora
$$
x^p + y^p = (x + y)(x + \zeta y)(x + \zeta^2 y) \cdots (x + \zeta^{p - 1} y) .
$$
Se l'anello $\mathbb{Z}[\zeta]$ avesse fattorizzazione unica, un ragionamento come quello della @prop:dio-mordell-minus-two arriverebbe lontano. Ma per $p = 23$ non ce l'ha. Kummer rimediò con i suoi numeri ideali. Nel 1850 dimostrò il teorema per ogni primo regolare $p$, cioè un primo che non divide nessuno dei numeratori dei numeri di Bernoulli $B_2, B_4, \dots, B_{p-3}$ [@kummer1850]. Sotto 100, solo 37, 59 e 67 sono irregolari. I numeri ideali di Kummer portarono agli ideali di T2.

## La dimostrazione di Wiles

La dimostrazione definitiva passò per le curve ellittiche. Negli anni Ottanta del Novecento Frey suggerì che una soluzione $a^p + b^p = c^p$ darebbe la curva $y^2 = x(x - a^p)(x + b^p)$, una curva troppo strana per essere modulare. Ribet dimostrò che non poteva essere modulare. Così il teorema sarebbe seguito dalla congettura di Taniyama e Shimura secondo cui ogni curva ellittica su $\mathbb{Q}$ è modulare, nel caso delle curve semistabili di questo tipo.

Andrew Wiles annunciò una dimostrazione di questo caso in conferenze a Cambridge nel giugno 1993. Un passaggio aveva una lacuna. Con Richard Taylor la colmò nel 1994, e i due articoli apparvero nel 1995 [@wiles1995; @taylorwiles1995]. T4 introduce le curve ellittiche, le forme modulari e le linee generali della dimostrazione.

::: check chk:dio-flt
1. Dimostra che una soluzione di $x^6 + y^6 = z^6$ dà una soluzione di $x^3 + y^3 = z^3$.
2. Scomponi $x^3 + y^3$ su $\mathbb{Z}[\zeta]$ con $\zeta = (-1 + \sqrt{-3})/2$.
3. Quali esponenti $n \leq 20$ risolve la @prop:dio-flt4?
:::
