---
title: Spazi compatti
source: content/G1-topology/05-compact-spaces/01-tcpt-covers.md
source_hash: "43d7328c"
translator: agent
reviewed_by: ""
---

Un ricoprimento aperto di uno spazio topologico $X$ è una famiglia di insiemi aperti la cui unione è $X$, come nella @def:cpt-open-cover. Un sottoricoprimento è una parte della famiglia che è ancora un ricoprimento.

::: definition def:tcpt-compact (Spazio compatto)
Uno spazio topologico $X$ è **compatto** quando ogni ricoprimento aperto di $X$ ha un sottoricoprimento finito. Un sottoinsieme $K$ di $X$ è compatto quando è compatto come sottospazio.
:::

::: lean def:tcpt-compact
:::

Per uno spazio metrico questa è la @def:cpt-compact. Un sottoinsieme $K$ di $X$ è compatto esattamente quando ogni famiglia di insiemi aperti di $X$ la cui unione contiene $K$ ha una parte finita la cui unione contiene $K$. Infatti gli insiemi aperti del sottospazio $K$ sono gli insiemi $U \cap K$ con $U$ aperto in $X$ (@def:spq-subspace). Quindi la compattezza di un sottoinsieme non dipende dallo spazio che lo contiene, come nella @prop:cpt-intrinsic.

Alcuni esempi:

- Uno spazio finito è compatto, poiché ha solo un numero finito di insiemi aperti. Lo è anche ogni spazio con solo un numero finito di insiemi aperti, come uno spazio indiscreto.
- Uno spazio discreto è compatto esattamente quando è finito: i punti formano un ricoprimento aperto e nessuna sua parte propria è un ricoprimento.
- Nella topologia cofinita ogni sottoinsieme $A$ è compatto. Prendi un ricoprimento aperto di $A$ e un suo insieme $U$ che incontra $A$. Allora $A \setminus U$ è finito, e un numero finito di altri insiemi del ricoprimento lo ricopre.
- L'intervallo $[0, 1]$ è compatto per il @thm:cpt-heine-borel, mentre $\mathbb{R}$ non lo è: gli intervalli $(-n, n)$ lo ricoprono, e un numero finito di questi ricopre solo un insieme limitato.
- Nella retta di Sorgenfrey l'insieme $[0, 1]$ non è compatto. Gli insiemi $[0, 1 - 1/n)$ con $n \ge 2$ e $[1, 2)$ sono aperti e ricoprono $[0, 1]$. Il punto $1$ appartiene solo a $[1, 2)$, e un numero finito degli altri insiemi lascia fuori tutto un intervallo $(1 - 1/m, 1)$.

I ricoprimenti con insiemi aperti si trasformano in famiglie di insiemi chiusi quando prendiamo i complementari. Una famiglia di insiemi ha la proprietà dell'intersezione finita quando ogni sua parte finita ha intersezione non vuota (@def:cpt-fip). La @fig:tcpt-fip mostra una famiglia di questo tipo.

::: figure fig:tcpt-fip {fig=g1-tcpt-fip width=0.75}
Quattro insiemi chiusi $F_1, \dots, F_4$ di un disco. Ogni coppia e ogni terna di questi insiemi ha un punto comune, e tutti e quattro hanno in comune il punto segnato. In uno spazio compatto questo accade sempre per una famiglia con la proprietà dell'intersezione finita.
:::

::: theorem thm:tcpt-fip (Compattezza con gli insiemi chiusi)
Uno spazio topologico $X$ è compatto esattamente quando ogni famiglia di insiemi chiusi di $X$ con la proprietà dell'intersezione finita ha intersezione non vuota.
:::

::: proof
Sia $\mathcal{F}$ una famiglia di insiemi chiusi e sia $\mathcal{U}$ la famiglia dei loro complementari, che sono aperti. Per le leggi di De Morgan, $\bigcap \mathcal{F} = \varnothing$ esattamente quando $\mathcal{U}$ ricopre $X$. Una parte finita di $\mathcal{F}$ ha intersezione vuota esattamente quando la parte corrispondente di $\mathcal{U}$ ricopre $X$. Quindi l'enunciato «ogni ricoprimento aperto ha un sottoricoprimento finito» afferma che una famiglia di insiemi chiusi con intersezione vuota ha una parte finita con intersezione vuota. Questa è la contronominale dell'enunciato del teorema.
:::

::: lean thm:tcpt-fip
:::

Ad esempio, gli insiemi chiusi $[n, \infty)$ di $\mathbb{R}$ hanno la proprietà dell'intersezione finita e intersezione vuota. Questa è un'altra dimostrazione che $\mathbb{R}$ non è compatto.

::: check chk:tcpt-covers
1. Lo spazio di Sierpiński è compatto? E $\mathbb{N}$ con la topologia cofinita?
2. Dimostra che $\mathbb{Z}$, come sottospazio di $\mathbb{R}$, non è compatto.
3. Usa il @thm:tcpt-fip per dimostrare che in uno spazio compatto ogni successione decrescente $F_1 \supseteq F_2 \supseteq \cdots$ di insiemi chiusi non vuoti ha intersezione non vuota.
:::
