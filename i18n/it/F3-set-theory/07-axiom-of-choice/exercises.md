---
title: Esercizi
source: content/F3-set-theory/07-axiom-of-choice/exercises.md
source_hash: "b1a4a338"
translator: agent
reviewed_by: ""
---

::: exercise exr:cho-finite-families {level=1}
Sia $\mathcal{F} = \{\{1, 2\}, \{3\}, \{2, 5, 7\}\}$.

1. Scrivi una funzione di scelta per $\mathcal{F}$, come insieme di coppie.
2. Quante funzioni di scelta ha $\mathcal{F}$?
3. Una famiglia di $n$ insieme disgiunti ha come cardinalità $k_1, \dots, k_n \ge 1$. Quante funzioni di scelta ha, e quante trasversali?
:::

::: exercise exr:cho-maximal-small {level=1}
Trova gli elementi massimali di ciascun insieme parzialmente ordinato e di' se ha un elemento massimo.

1. $\{1, 2, \dots, 10\}$ ordinato per divisibilità.
2. I sottoinsiemi propri di $\{1, 2, 3\}$, ordinati per inclusione.
3. $\mathbb{Z}$ con il suo ordine usuale.
:::

::: exercise exr:cho-chains-bounds {level=1}
1. In $\mathcal{P}(\omega)$ ordinato per inclusione, trova i maggioranti della catena degli insiemi $\{0, 1, \dots, n\}$ per $n \in \omega$. Qual è il minimo?
2. Nell'intervallo $(0, 1)$ con il suo ordine usuale, la catena $(0, \tfrac{1}{2})$ ha un maggiorante? La catena $(0, 1)$?
3. Spiega perché $(0, 1)$ non ha elementi massimali, e quale ipotesi del lemma di Zorn non è soddisfatta.
:::

::: exercise exr:cho-forms-proof {level=2}
Dimostra direttamente, in ZF, che il punto 2 della @prop:cho-forms implica il punto 1, e che il punto 3 implica il punto 2. Per la seconda, usa la proiezione dall'insieme delle coppie $(i, a)$ con $a \in A_i$ su $I$.
:::

::: exercise exr:cho-independent-graph {level=2}
1. Dimostra con il lemma di Zorn, e non con il lemma di Tukey, che ogni grafo ha un insieme indipendente massimale.
2. Sia $G$ il grafo su $\omega$ con un arco tra $n$ e $n + 1$ per ogni $n$. Mostra che i numeri pari formano un insieme indipendente massimale. Trova un insieme indipendente massimale che contenga $1$ e $4$.
:::

::: exercise exr:cho-finite-extension {level=2}
Dimostra, per induzione sulla cardinalità e senza usare la scelta, che ogni ordine parziale su un insieme finito ammette un'estensione lineare. Poi dimostra che un ordine parziale finito con esattamente un'estensione lineare è un ordine totale.
:::

::: exercise exr:cho-count-extensions {level=2 compute=true}
Usa il pacchetto `examples/F3/zorn`, oppure conta a mano.

1. Conta le estensioni lineari dell'ordine senza coppie confrontabili su $n$ punti, per $n = 1, \dots, 5$. Dai la formula.
2. Conta le estensioni lineari di $\{0, 1\} \times \{0, 1\}$ con l'ordine $(a, b) \le (c, d)$ se $a \le c$ e $b \le d$.
3. Conta le estensioni lineari dei sottoinsiemi di $\{1, 2, 3\}$ ordinati per inclusione.
4. Conta le estensioni lineari dei divisori di $12$, e confronta con la @fig:cho-szpilrajn.
:::

::: exercise exr:cho-szpilrajn-step {level=3}
Sia $M$ un ordine parziale su $A$ e siano $a, b \in A$ non confrontabili in $M$. Dimostra che $M' = M \cup \{(x, y) : x \mathrel{M} a \text{ e } b \mathrel{M} y\}$ è un ordine parziale. Questo completa la dimostrazione del @thm:cho-szpilrajn.
:::

::: exercise exr:cho-zorn-from-hausdorff {level=3}
Dimostra in ZF che il principio di massimalità di Hausdorff (@prop:cho-hausdorff) implica il lemma di Zorn.
:::

::: exercise exr:cho-comparability-choice {level=3}
Dimostra in ZF che l'enunciato «ogni insieme si inietta in qualche ordinale» implica l'assioma della scelta. Poi spiega come la @prop:cho-comparability riconduce la confrontabilità a questo enunciato, e dove la sua dimostrazione usa il rimpiazzamento.
:::

::: exercise exr:cho-tukey-choice {level=3}
Dimostra in ZF che il lemma di Tukey implica l'assioma della scelta. Mostra che le funzioni di scelta parziali di una famiglia $\mathcal{F}$ di insiemi non vuoti, come insiemi di coppie, formano una famiglia di carattere finito.
:::

::: exercise exr:cho-dc-cc {level=3}
Dimostra in ZF che la scelta dipendente implica la scelta numerabile. Sia $(A_n)_{n \in \omega}$ una famiglia di insiemi non vuoti. Applica $\mathsf{DC}$ all'insieme delle successioni finite $(a_0, \dots, a_{n-1})$ con $a_i \in A_i$, e alla relazione «$t$ estende $s$ di un termine».
:::

::: exercise exr:cho-total-order {level=3}
1. Dimostra dal @thm:cho-szpilrajn che ogni insieme ammette un ordine totale.
2. Dimostra che ogni insieme $A$ con un ordine totale $\le$ e una funzione che sceglie l'elemento minimo di ogni sottoinsieme non vuoto è ben ordinato da $\le$.
3. Spiega perché il punto 1 non dà il teorema del buon ordinamento.
:::

::: exercise exr:cho-zermelo-proofs {level=4 source=zermelo1908b}
Leggi la dimostrazione di Zermelo del 1904 [@zermelo1904] e la sua seconda dimostrazione del 1908 [@zermelo1908b], nella traduzione di van Heijenoort. Come usa ciascuna dimostrazione la funzione di scelta, e come dimostra che la lista copre l'intero insieme? Confronta entrambe con la dimostrazione del @thm:cho-well-ordering, che usa gli ordinali e il teorema di Hartogs.
:::

::: exercise exr:cho-zorn-paper {level=4 source=zorn1935}
Leggi l'articolo di Zorn del 1935 [@zorn1935]. Enuncia il suo principio di massimalità nel linguaggio di questo capitolo. Quali teoremi di algebra dimostra con esso, e quale passo di ciascuna dimostrazione verifica che una catena ha un maggiorante?
:::

::: exercise exr:cho-kuratowski-paper {level=4 source=kuratowski1922}
Leggi la parte dell'articolo di Kuratowski del 1922 [@kuratowski1922] che enuncia il suo principio di massimalità per famiglie di insiemi. Confrontalo con il lemma di Zorn e con il lemma di Tukey. Quale ipotesi pone sulla famiglia, e come l'articolo la dimostra?
:::

::: exercise exr:cho-szpilrajn-paper {level=4 source=szpilrajn1930}
Leggi l'articolo di Szpilrajn del 1930 [@szpilrajn1930]. Quale principio di scelta usa per estendere un ordine parziale, e come si confronta il suo passo da un ordine parziale a uno più grande con l'ordine $M'$ del @thm:cho-szpilrajn?
:::
